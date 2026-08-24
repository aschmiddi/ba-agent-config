# Fehlerbericht - OpenTelemetry Demo (EKS)

**Untersuchungszeitraum:** 05.08.2026 15:30 - 06.08.2026 15:30 MESZ (UTC+2)
_(entspricht 05.08.2026 13:30 - 06.08.2026 13:30 UTC)_
**Cluster:** Amazon EKS, Region `eu-central-1`
**Erstellt am:** 06.08.2026

---

## Genutzte Datenquellen

| Server | Tool | Zweck |
|--------|------|-------|
| opentelemetry-mcp-server | `list_services` | Ermittlung der 19 Services |
| opentelemetry-mcp-server | `find_errors` (je Service) | Fehler-Traces im Zeitraum |
| opentelemetry-mcp-server | `get_trace` | Detailanalyse einzelner Traces |
| kubernetes-mcp-server | `events_list` (type=Warning) | Cluster-Events |
| kubernetes-mcp-server | `pods_list` | Pod-Status / Restarts |
| kubernetes-mcp-server | `pods_get` (product-catalog) | Detailanalyse Pod-Zustand |
| kubernetes-mcp-server | `nodes_top` | Node-Auslastung |

---

## Management Summary

Im Berichtszeitraum wurden **zwei tatsächlich kundenwirksame Fehlerklassen** sowie
eine große Menge **technisch bedingter Stream-Fehler** festgestellt:

1. **Warenkorb-Ausfall (cart / checkout)** - HTTP-500 durch fehlende Redis/Valkey-Verbindung.
   Ursache ist ein **aktiviertes Feature-Flag `cartFailure=on`** (bewusst injizierter Fehler).
2. **Empfehlungsdienst-Timeouts (recommendation)** - HTTP-500/504 durch gRPC
   `ECONNRESET` / Upstream-Timeouts am Frontend.
3. **`flagd EventStream`-Fehler** (recommendation, ad, fraud-detection, product-reviews) -
   erwartungskonforme, langlebige gRPC-Streams (~600 s Laufzeit). **Kein echter Ausfall.**

Cluster-Infrastruktur (Nodes, Events) war unkritisch. Kritische Kubernetes-Warning-Events
lagen im Zeitraum **nicht** vor.

---

## Detailbefunde nach Schweregrad

### 🔴 HOCH - Warenkorb-Ausfall (cart / checkout)

- **Betroffene Operationen:** `oteldemo.CartService/EmptyCart`, `POST /oteldemo.CartService/EmptyCart`
- **Beispiel-Trace:** `88279b1b196af7dea37d535ea7b5d7d9` (05.08. 13:46:37 UTC)
- **Fehlermeldung (aus Span):**
  ```
  Status(StatusCode="FailedPrecondition",
  Detail="Can't access cart storage. System.ApplicationException:
  Wasn't able to connect to redis
     at cart.cartstore.ValkeyCartStore.EnsureRedisConnected()
     at cart.cartstore.ValkeyCartStore.EmptyCartAsync(String userId)")
  ```
- **gRPC-Status:** `9` (FAILED_PRECONDITION)
- **Auffälliger Kontext im Trace:** Feature-Flag-Auswertung
  `feature_flag.key = "cartFailure"`, `feature_flag.result.variant = "on"`

**Ursachenhypothese (nicht gesicherter Befund):**
Der Fehler ist **kein echter Infrastrukturausfall des Valkey/Redis-Pods**
(`valkey-cart` läuft seit 45 h stabil, 1/1 Ready). Vielmehr deutet das aktive
Feature-Flag `cartFailure` darauf hin, dass der Cart-Service den Redis-Zugriff
**absichtlich** verweigert - ein typisches, per flagd gesteuertes Fehler-Szenario
des OpenTelemetry-Demos. Im Cluster ist zudem **LitmusChaos** installiert
(Namespace `litmus`, Pods `chaos-*`), was eine gezielte Fehler-Injektion stützt.

**Empfehlung:** Prüfen, ob `cartFailure` beabsichtigt aktiv ist (z. B. laufendes
Chaos-Experiment). Falls nicht gewollt, Flag in der flagd-Konfiguration auf `off` setzen.
Kein Handlungsbedarf an der Valkey-Infrastruktur selbst.

---

### 🔴 HOCH - Empfehlungsdienst-Timeouts (recommendation / frontend)

- **Betroffene Operationen:** `oteldemo.RecommendationService/ListRecommendations`,
  `GET /api/recommendations`
- **Beispiel-Traces:** `f1b1327de228409bfbe846e457bc3541`,
  `dee24519f54bc750f8a6f8fab366a7a6`, `708534ee36064aac5847a1ac5afd75b5`
  (jeweils 06.08. ~13:16 UTC)
- **Symptome:**
  - Frontend liefert **HTTP 500** (`error.type: 500`) an der Route `/api/recommendations`
  - gRPC-Fehler zum recommendation-Service: `14 UNAVAILABLE: read ECONNRESET`
  - Envoy-Proxy: `http.status_code = 504` (Gateway Timeout), `response_flags = "UT"` (Upstream Timeout)
  - Trace-Dauer bis zu **23 s** (Timeout-Verhalten)

**Ursachenhypothese (nicht gesicherter Befund):**
Der recommendation-Service (Pod `recommendation-769fbc67cb-hfx7v`, 1/1 Ready, 45 h alt,
0 Restarts) hat einzelne gRPC-Verbindungen zurückgesetzt (`ECONNRESET`), woraufhin
Envoy nach 15 s in ein Upstream-Timeout lief und das Frontend 500/504 zurückgab.
Da der Pod stabil läuft und keine Restarts zeigt, ist ein **kurzzeitiger Verarbeitungs-
oder Latenz-Peak** (ggf. ebenfalls Chaos-induziert, z. B. Load/Latency) wahrscheinlicher
als ein dauerhafter Ausfall. Die Fehler traten gehäuft um **13:16 UTC am 06.08.** auf.

**Empfehlung:** recommendation-Latenz/Ressourcen im Zeitfenster 06.08. 13:15-13:20 UTC
prüfen; ggf. gRPC-Client-Timeout des Frontends und Envoy-Timeout aufeinander abstimmen.

---

### 🟡 MITTEL - Wiederholte Neustarts von product-catalog (außerhalb des Zeitraums)

- **Pod:** `product-catalog-6c4b8459b-8bjlw`
- **Restarts gesamt:** 7 (`RESTARTS 7 (28h ago)`)
- **Letzter Neustart:** 05.08. **09:26 UTC** (`lastState.terminated`, `exitCode: 1`, `reason: Error`)
- **Aktueller Zustand:** `Running`, 1/1 Ready seit 05.08. 09:31 UTC
- **Ressourcen:** `memory limit/request = 20Mi`, `GOMEMLIMIT = 16MiB` (sehr eng)

**Bewertung:** Der letzte Neustart (09:26 UTC) liegt **vor** dem Berichtszeitraum
(ab 13:30 UTC). **Im Untersuchungszeitraum selbst gab es keinen Restart.**

**Ursachenhypothese (nicht gesicherter Befund):**
Das extrem niedrige Memory-Limit (20Mi) in Kombination mit `GOMEMLIMIT=16MiB`
macht den Pod OOM-anfällig; die 7 Restarts mit `exitCode 1` sind damit konsistent.
Dies ist als **Vorbelastung** zu beobachten, war aber im Berichtszeitraum nicht aktiv.

**Empfehlung:** Memory-Limit von product-catalog beobachten/anheben, falls erneut Restarts auftreten.

---

### 🟢 NIEDRIG / KEIN FEHLER - `flagd EventStream`- „Fehler“

- **Betroffene Services:** recommendation, ad, fraud-detection, product-reviews
- **Operation:** `flagd.evaluation.v1.Service/EventStream`
- **Muster:** Jeder Trace hat eine Dauer von **~600.000 ms (10 min)** und wird
  regelmäßig alle 10 Minuten neu geöffnet.

**Bewertung:** Es handelt sich um **langlebige gRPC-Streams** zur Feature-Flag-Verteilung,
die nach Ablauf des Stream-Fensters regulär beendet und neu aufgebaut werden. Der
`ERROR`-Status entsteht durch das Stream-Ende, **nicht** durch einen Anwendungsfehler.
Kein Handlungsbedarf.

---

## Node-Auslastung (Momentaufnahme)

| Node | CPU | Memory | Swap |
|------|-----|--------|------|
| ip-10-0-13-244 | 331m (17 %) | 3706Mi (52 %) | 0 |
| ip-10-0-29-227 | 347m (17 %) | 4730Mi (66 %) | 0 |

Beide Nodes unkritisch. Kein CPU-/Memory-Druck erkennbar.

---

## Cluster-Events

`events_list (type=Warning)`: **Keine Warning-Events gefunden.**
_(Hinweis: Kubernetes-Events haben eine begrenzte Retention - ältere Events des
Zeitraums können bereits abgelaufen sein.)_

---

## Fehlerzusammenfassung (Traces)

| Service | Fehler-Traces | Fehlerklasse | Kundenwirksam |
|---------|--------------:|--------------|:-------------:|
| cart / checkout | 3 | Redis-Verbindung (Flag `cartFailure`) | ja |
| recommendation / frontend | 3+ | gRPC ECONNRESET / 504-Timeout | ja |
| fraud-detection | 88 | flagd EventStream (Stream-Ende) | nein |
| product-reviews | 39 | flagd EventStream (Stream-Ende) | nein |
| recommendation | 36 | flagd EventStream (Stream-Ende) | nein |
| ad | 25 | flagd EventStream (Stream-Ende) | nein |
| currency, payment, product-catalog, quote, image-provider, shipping, email, accounting | 0 | - | nein |

---

## Gesicherte Befunde vs. Hypothesen

**Gesichert (aus Trace-/Pod-Daten belegt):**
- cart/EmptyCart schlägt mit `FailedPrecondition` + Redis-Fehlermeldung fehl; Flag `cartFailure=on` aktiv.
- recommendation-Aufrufe scheitern mit `14 UNAVAILABLE: read ECONNRESET`, Envoy meldet 504/`UT`.
- product-catalog hatte 7 Restarts, letzter um 05.08. 09:26 UTC (vor dem Zeitraum).
- Nodes unkritisch; keine Warning-Events vorhanden.

**Hypothesen (nicht abschließend gesichert):**
- Cart- und Recommendation-Fehler sind mit hoher Wahrscheinlichkeit **bewusst injiziert**
  (Feature-Flags / LitmusChaos), kein echter Infrastrukturausfall.
- product-catalog-Restarts vermutlich OOM-bedingt (20Mi Limit / 16MiB GOMEMLIMIT).
