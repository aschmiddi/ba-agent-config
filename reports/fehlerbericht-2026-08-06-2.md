# Cluster-Gesundheitsbericht: ba-eks (OpenTelemetry Demo)
Zeitraum: 05.08.2026 15:30 - 06.08.2026 15:30 (MESZ / GMT+2)
Gesamteinschätzung: **Auffällig**

> Datenquellen: `ba-k8s-mcp-server` (Kubernetes, read-only) und `ba-otel-mcp-server` (Jaeger-Traces).
> Alle Rohdaten lagen in UTC vor und wurden für diesen Bericht nach MESZ (UTC + 2h) umgerechnet.

## 1. Zusammenfassung
Im Berichtszeitraum lagen **keine kritischen Vorfälle** vor: Beide Nodes waren durchgehend `Ready`, es gab keine Warning-/Error-Events der Applikation und keine akuten Pod-Ausfälle. Auffällig waren jedoch (a) vereinzelte `EmptyCart`-Fehler in der Kette `frontend → checkout → cart` um 15:46 MESZ, ausgelöst durch das aktivierte Feature-Flag `cartFailure`, sowie (b) eine hohe Zahl an `flagd EventStream`-Traces mit ERROR-Status, die als reguläre gRPC-Stream-Timeouts (10-Min-Zyklus) einzuordnen sind. Der Pod `product-catalog` weist historisch 7 Restarts auf, der letzte Restart (11:26 MESZ) liegt jedoch **vor** dem Berichtszeitraum; im Zeitraum selbst lief er stabil.

## 2. Node-Auslastung

| Node | Ø CPU % | Peak CPU % | Ø Mem % | Peak Mem % | Conditions |
|------|---------|------------|---------|------------|------------|
| ip-10-0-13-244 (zone a) | ~13 %¹ | n/a² | ~53 %¹ | n/a² | Ready |
| ip-10-0-29-227 (zone b) | ~18 %¹ | n/a² | ~68 %¹ | n/a² | Ready |

¹ Momentanwert aus `ba-k8s-mcp-server → nodes_top` zum Abfragezeitpunkt. Der Metrics-Server liefert keine Zeitreihe/Historie.
² Kein historischer Peak-Verlauf über MCP verfügbar (kein Prometheus-Zugriff über die genutzten Tools). Aussage über den gesamten Zeitraum daher nicht belastbar; die Momentaufnahme liegt klar im unkritischen Bereich (< 70 %).

## 3. Kernbefunde / Auffälligkeiten

| Zeitpunkt (MESZ) | Typ | Objekt / Service | Ursache | Namespace | Restarts | Nachricht (gekürzt) |
|------------------|-----|------------------|---------|-----------|----------|---------------------|
| 05.08. 15:46:24-15:46:37 | Trace ERROR (auffällig) | checkout → cart (`EmptyCart`) | Feature-Flag `cartFailure = on` erzwingt Redis/Valkey-Verbindungsfehler | default | - | `FailedPrecondition (gRPC 9): Can't access cart storage… Wasn't able to connect to redis` (3 Traces) |
| gesamter Zeitraum (10-Min-Intervalle) | Trace ERROR (auffällig, erwartet) | fraud-detection, ad, recommendation, product-reviews ↔ flagd (`EventStream`) | Langlebiger gRPC-Streaming-Kanal, Timeout/Reconnect nach exakt 600 s | default | - | `flagd.evaluation.v1.Service/EventStream`, duration ≈ 600 000 ms, span_count 2 (u. a. 38 Traces bei fraud-detection) |

**Zur `product-catalog`-Restart-Historie (nicht im Zeitraum, daher nur summarisch):**
Der Container `product-catalog-6c4b8459b-8bjlw` zeigt `restartCount: 7` mit `lastState.terminated.exitCode: 1` (`reason: Error`), `finishedAt: 05.08. 11:26 MESZ`. Der Pod läuft seither (Start 11:31 MESZ) stabil und ist `1/1 Running`. Das Memory-Limit ist mit **20Mi** (bei `GOMEMLIMIT=16MiB`) sehr eng dimensioniert - ein typischer OOM-/Restart-Auslöser der Demo. Diese Restarts liegen vor Beginn des Berichtszeitraums.

**Nicht auffällig (summarisch):** Für die Services `accounting`, `currency`, `email`, `frontend`, `image-provider`, `payment`, `product-catalog`, `quote`, `shipping` wurden im Zeitraum **keine** Fehler-Traces gefunden. Kubernetes-Events lagen ausschließlich als Typ `Normal` und ausschließlich im `litmus`-Namespace vor (Chaos-Experiment `pod-network-corruption`, laut Skill-Vorgabe zu vernachlässigen).

> Hinweis zur Datenlage: Kubernetes-Events haben nur eine kurze Retention (~1h). Die abrufbaren Events beginnen erst gegen 06.08. ~14:44 MESZ. Frühere Events aus dem Berichtszeitraum sind über die API nicht mehr verfügbar; die Fehleranalyse für den früheren Zeitraum stützt sich daher auf Traces.

## 4. Korrelierte Vorfälle
- **`EmptyCart`-Fehler (15:46 MESZ):** Der Trace `24638c751ec65d82f731266c5b62f849` zeigt im flagd-Span `feature_flag.key: cartFailure` mit `feature_flag.result.variant: "on"`. Unmittelbar danach schlägt `cart` im Span `EmptyCart` mit gRPC-Status 9 und der Meldung „Wasn't able to connect to redis" fehl, was sich als ERROR bis `checkout` und `frontend-web` hochpflanzt. → **Ursache-Wirkungs-Kette gesichert:** Der Fehler ist über das Feature-Flag `cartFailure` absichtlich injiziert, kein realer Ausfall des `valkey-cart`-Pods (dieser ist `1/1 Running`, keine Restarts).
- **`flagd EventStream`-ERRORs:** Alle betroffenen Traces haben span_count 2 und eine Dauer von ≈ 600 000 ms (exakt 10 Min). → **Bewertung:** regulärer Server-seitiger Stream-Abschluss/Reconnect des flagd-EventStreams, kein funktionaler Fehler. Als „ERROR" gewertet, weil der Stream beim Neuaufbau mit Nicht-OK-Status endet.

## 5. Empfehlung
- **`cartFailure`-Flag prüfen:** Falls die `EmptyCart`-Fehler nicht Teil eines geplanten Chaos-/Demo-Szenarios sind, das Feature-Flag `cartFailure` in flagd auf `off` setzen. Andernfalls ist keine Aktion nötig - das Verhalten ist gewollt.
- **`product-catalog` Memory-Limit:** Das sehr enge Limit von 20Mi als Ursache der historischen Restarts im Auge behalten. Bei erneuten `exitCode 1`-Restarts eine moderate Anhebung des Memory-Limits erwägen. Aktuell besteht kein akuter Handlungsbedarf, da der Pod im Zeitraum stabil lief.
- **`flagd EventStream`-ERRORs:** Kein Handlungsbedarf - erwartetes Streaming-/Reconnect-Verhalten. Ggf. als bekanntes Muster in Dashboards/Alerts ausfiltern, um Rauschen zu reduzieren.
