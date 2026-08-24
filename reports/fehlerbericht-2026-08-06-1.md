# Fehlerbericht - OpenTelemetry Demo (EKS)

**Untersuchungszeitraum:** 05.08.2026 15:30 - 06.08.2026 15:30 MESZ (UTC+2)
**Entspricht (UTC):** 2026-08-05T13:30:00Z - 2026-08-06T13:30:00Z
**Cluster/Region:** eu-central-1
**Namespaces:** default, kube-system, litmus
**Erstellt am:** 06.08.2026

## Datenquellen

| MCP-Server | Tool | Zweck |
|---|---|---|
| kubernetes-mcp-server | `events_list` (type=Warning) | Cluster-Warnings/Errors |
| kubernetes-mcp-server | `pods_list` | Pod-Status & Restarts |
| kubernetes-mcp-server | `pods_get` | Detailanalyse product-catalog |
| kubernetes-mcp-server | `pods_log` (previous) | Crash-Logs product-catalog |
| opentelemetry-mcp-server | `list_services` | Service-Discovery (19 Services) |
| opentelemetry-mcp-server | `find_errors` (pro Service) | Fehler-Traces |
| opentelemetry-mcp-server | `get_trace` | Root-Cause-Analyse einzelner Traces |

---

## Zusammenfassung (Executive Summary)

Im Berichtszeitraum wurden **keine kritischen Kubernetes-Events** (type=Warning) gemeldet und **kein Pod befand sich in CrashLoopBackOff, OOMKilled oder Pending/Failed**. Alle Anwendungs- und Infrastruktur-Pods liefen zum Abfragezeitpunkt im Status `Running`.

Auf Trace-Ebene wurden drei relevante Fehlerbilder identifiziert:

1. **[NIEDRIG - Rauschen]** Zahlreiche `flagd.evaluation.v1.Service/EventStream`-„Fehler" mit exakt ~600.000 ms (10 Min.) Dauer - technisch bedingtes Verhalten langlebiger gRPC-Streams, **kein funktionaler Ausfall**.
2. **[MITTEL - injiziert]** `cart`/`checkout` `EmptyCart`-Fehler am 05.08. - Ursache ist das aktive Feature-Flag `cartFailure`, **kein realer Infrastrukturausfall**.
3. **[HOCH]** `frontend` `/api/recommendations` mit HTTP 500 am 06.08. gegen Ende des Zeitraums - der `recommendation`-Service antwortete mit `ECONNRESET` / Upstream-Timeout (Envoy 504).

Zusätzlich fiel bei `product-catalog` eine kritisch niedrige Memory-Konfiguration (Limit 20 Mi) mit 7 historischen Restarts auf - die letzte Terminierung lag jedoch **vor** dem Berichtszeitraum.

---

## 1. Kubernetes-Events

- **Abfrage:** `kubernetes-mcp-server → events_list` (fieldSelector `type=Warning`)
- **Ergebnis:** `# No events found`

**Befund:** Keine Warning-Events im Cluster vorhanden. Hinweis: EKS/Kubernetes hält Events standardmäßig nur ~1 Stunde vor; ältere Events innerhalb des 24h-Fensters können daher nicht mehr abrufbar sein. Der Befund „keine Events" bezieht sich somit gesichert auf das jüngste Zeitfenster.

---

## 2. Pod-Status

- **Abfrage:** `kubernetes-mcp-server → pods_list`, `pods_get`, `pods_log`

Alle Pods im Status `Running`. Keine `CrashLoopBackOff`, `OOMKilled`, `Pending` oder `Failed`.

### Auffälligkeit: product-catalog (nicht akut)
 
 
| Merkmal | Wert |
|---|---|
| Pod | `product-catalog-6c4b8459b-8bjlw` |
| Restarts | 7 |
| Letzte Terminierung | 2026-08-05T09:26:30Z (Exit-Code 1, reason=Error) |
| Aktueller Start | 2026-08-05T09:31:48Z |
| Memory Limit / Request | 20 Mi / 20 Mi |
| GOMEMLIMIT | 16 MiB |

**Bewertung:** Die letzte Terminierung (09:26Z) liegt **vor** dem Berichtsbeginn (13:30Z). Im Berichtszeitraum trat **kein** weiterer Restart auf; der Pod ist seit ~04:00 h vor Berichtsbeginn stabil `Ready`.

**Ursachenhypothese (nicht gesichert):** Das sehr knappe Memory-Limit von 20 Mi (bzw. `GOMEMLIMIT=16MiB`) ist ein plausibler Auslöser der historischen Restarts (mögliche OOM-Situationen unter Last). `pods_log --previous` lieferte keine Logzeilen der vorherigen Instanz, sodass die genaue Abbruchursache nicht abschließend belegt werden kann. Eine Erhöhung des Memory-Limits sollte als Vorsichtsmaßnahme geprüft werden.

---

## 3. Fehler-Traces (OpenTelemetry / Jaeger)

Abfrage `find_errors` je Service über den gesamten Zeitraum. Übersicht der Trefferzahlen:

| Service | Anzahl Fehler-Traces | Charakter |
|---|---|---|
| fraud-detection | 88 | flagd EventStream (Rauschen) |
| product-reviews | 39 | flagd EventStream (Rauschen) |
| recommendation | 36 | flagd EventStream (Rauschen) + reale ECONNRESET |
| ad | 25 | flagd EventStream (Rauschen) |
| flagd | mehrere | EventStream server-seitig (Rauschen) |
| frontend / frontend-web | 3 | **HTTP 500 /api/recommendations (real)** |
| cart / checkout | 3 | **EmptyCart FailedPrecondition (injiziert)** |
| accounting, currency, email, payment, shipping, quote, image-provider, frontend-proxy, product-catalog | 0 | keine |

### 3.1 [NIEDRIG] flagd EventStream „Fehler" - technisches Rauschen

- **Operation:** `flagd.evaluation.v1.Service/EventStream`
- **Muster:** Jeweils exakt ~600.000 ms (= 10 Minuten) Dauer, span_count 2, danach neuer Trace.

**Bewertung:** Dieses Muster entspricht dem erwarteten Verhalten langlebiger gRPC-Streaming-Verbindungen zum Feature-Flag-Dienst `flagd`: Der Stream wird periodisch (alle 10 Min.) beendet und neu aufgebaut, was als ERROR-Span erfasst wird. Es liegt **kein funktionaler Ausfall** vor - die abhängigen Services (fraud-detection, recommendation, ad, product-reviews) waren durchgehend verfügbar. Diese Traces sollten bei der Alarmierung ausgefiltert werden, um Alert-Fatigue zu vermeiden.

### 3.2 [MITTEL] cart / checkout - EmptyCart FailedPrecondition (injiziert)

- **Beispiel-Trace:** `88279b1b196af7dea37d535ea7b5d7d9` (05.08. 13:46:37Z)
- **Betroffen:** `cart` (`POST /oteldemo.CartService/EmptyCart`), aufgerufen von `checkout`
- **gRPC-Status:** 9 (FailedPrecondition)
- **Fehlerdetail:**
  ```
  Can't access cart storage. System.ApplicationException: Wasn't able to connect to redis
     at cart.cartstore.ValkeyCartStore.EnsureRedisConnected() ... ValkeyCartStore.cs:line 101
     at cart.cartstore.ValkeyCartStore.EmptyCartAsync(String userId) ... ValkeyCartStore.cs:line 194
  ```
- **Korrelierender Kontext im selben Trace:** Feature-Flag `cartFailure` mit `feature_flag.result.variant = "on"`.

**Ursachenhypothese (gut gestützt):** Der Fehler ist **absichtlich per Feature-Flag `cartFailure` injiziert** (typisches OpenTelemetry-Demo-Szenario). Es handelt sich **nicht** um einen realen Ausfall des `valkey-cart`-Stores - dieser Pod (`valkey-cart-9b8db7f4c-v6h59`) lief im Berichtszeitraum durchgehend (45 h, 0 Restarts). Auffällig ist zudem, dass die Fehler ausschließlich zu Beginn des Zeitraums (05.08. ~13:46Z) auftraten und danach nicht mehr - konsistent mit einem zeitweise aktivierten Flag.

**Empfehlung:** Prüfen, ob das Flag `cartFailure` unbeabsichtigt aktiv war/ist. Falls es sich um Testbetrieb (Litmus/Chaos ist im Cluster präsent) handelt, kann der Befund als erwartet eingestuft werden.

### 3.3 [HOCH] frontend /api/recommendations - HTTP 500 (real)

- **Beispiel-Trace:** `f1b1327de228409bfbe846e457bc3541` (06.08. 13:16:00Z), Dauer 23,2 s
- **Weitere:** `dee24519...` (13:16:10Z), `708534ee...` (13:16:14Z) - 3 Fehler innerhalb ~15 s
- **Fehlerkette:**
  - `frontend-web` GET → HTTP **504 Gateway Timeout**
  - `frontend-proxy` (Envoy) → `response_flags: UT` (Upstream Timeout), 15 s, `http.status_code 504`
  - `frontend` gRPC-Client → `oteldemo.RecommendationService/ListRecommendations`: **`14 UNAVAILABLE: read ECONNRESET`**
  - Next.js API-Route `/api/recommendations` → HTTP **500**

**Ursachenhypothese (gut gestützt):** Der `recommendation`-Service hat die gRPC-Verbindung zurückgesetzt (`ECONNRESET`), woraufhin das Envoy-Proxy nach 15 s in ein Upstream-Timeout lief und der Client einen 500 an den Browser lieferte. Die Häufung dreier Fehler in einem sehr engen Fenster (13:16Z, kurz vor Berichtsende) deutet auf eine kurzzeitige Instabilität/Nichtverfügbarkeit des `recommendation`-Service hin (z. B. kurzer Neustart, GC-Pause oder Überlastung).

**Einschränkung:** Der `recommendation`-Pod (`recommendation-769fbc67cb-hfx7v`) zeigte in `pods_list` 0 Restarts und Status `Running`. Ein Container-Neustart als Ursache ist damit unwahrscheinlich; plausibler sind eine transiente Überlast, ein temporäres Netzwerkproblem oder ein kurzer Blockierungszustand innerhalb des Prozesses. Eine abschließende Bestätigung würde Pod-Logs des `recommendation`-Service um 13:16Z sowie CPU/Memory-Metriken erfordern.

---

## Priorisierte Handlungsempfehlungen

| Prio | Befund | Empfehlung |
|---|---|---|
| **HOCH** | recommendation ECONNRESET / 504 (06.08. 13:16Z) | Logs & Ressourcenmetriken des `recommendation`-Pods um den Vorfallszeitpunkt prüfen; ggf. Ressourcen-Limits, Readiness-Probes und Client-Timeouts überprüfen. |
| MITTEL | cart `cartFailure`-Flag aktiv | Feature-Flag-Status in `flagd` verifizieren; falls nicht für Tests gewollt, deaktivieren. |
| MITTEL | product-catalog Memory-Limit 20 Mi, 7 Restarts (historisch) | Memory-Limit/-Request anheben und OOM-Verhalten beobachten. |
| NIEDRIG | flagd EventStream „Fehler" | In Alarmierung/Dashboards als bekanntes Rauschen ausfiltern (10-Min-Streams). |

---

## Hinweise zur Datengrundlage

- Kubernetes-Events sind aufgrund der Standard-Retention nur eingeschränkt historisch verfügbar.
- `pods_list`/`pods_get` liefern den Zustand zum Abfragezeitpunkt; historische Restart-Zeitpunkte wurden über `lastState.terminated` rekonstruiert.
- Alle Trace-Zeitstempel sind in UTC angegeben.
- Es wurden ausschließlich lesende Operationen durchgeführt.
