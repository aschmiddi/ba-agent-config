---
name: eks-24h-health-report
description: Erstellt einen 24-Stunden-Gesundheitsbericht für ein EKS-Cluster. Beantwortet die Fragen, ob in den letzten 24 Stunden kritische Events aufgetreten sind, ob der Pod-Status kritisch war (CrashLoopBackOff, OOMKilled, Restarts, Pending/Failed) und wie hoch die Node-Auslastung (CPU/Memory) war. Kombiniert dafür Metrik-, Trace- und Log-Daten aus dem OpenTelemetry-MCP-Server mit Ressourcenzustands- und Event-Daten aus dem Kubernetes-MCP-Server. Diese Skill immer verwenden, wenn nach einem "24h-Bericht", "Tagesbericht", "Cluster-Status", "Health-Check", "kritischen Events" oder einer Zusammenfassung des Cluster-Zustands über einen Zeitraum gefragt wird.

tools:
  - ba-k8s-mcp-server
  - ba-otel-mcp-server
---

# EKS 24h-Gesundheitsbericht

Diese Skill erzeugt einen textuellen Bericht über den Zustand eines EKS-Clusters in den letzten 24 Stunden. Dabei werden zwei Quellen genutzt: Der Kubernetes-MCP-Server liefert den Zustand der Ressourcen (Ist-Zustand, diskret), der OpenTelemetry-MCP-Server liefert den Verlauf (Traces/Logs). Die Kombination beider Quellen erlaubt eine belastbare Aussage darüber, ob ein auffälliges Event  kritisch war oder wo eine Anomalie entstanden ist.

## Voraussetzungen

- Zugriff auf einen **Kubernetes-MCP-Server** `/ba-k8s-mcp-server` mit Lesezugriff `--read-only` auf: Pods, Nodes, Events, ...
- Zugriff auf einen **OpenTelemetry-MCP-Server** `ba-otel-mcp-server` mit Zugriff auf Jaeger-Traces  
- Falls einer der beiden MCP-Server nicht verfügbar ist: Bericht trotzdem erstellen, aber den fehlenden Abschnitt explizit als "nicht verfügbar" kennzeichnen
## Ablauf

### 1. Zeitraum bestimmen

Standard: `now - 24h` bis `now`. Wenn der Nutzer einen anderen Zeitraum nennt ("letzte Woche", "seit dem Deployment"), diesen übernehmen und im Bericht explizit als Kopfzeile ausweisen.

### 2. Kubernetes-MCP: Ressourcenzustand abfragen

Ermittle mit den verfügbaren Tools folgendes:
- Status der Pods und Nodes in einer Tabelle; alle kritischen Cluster-Events (Warning/Error) im Zeitraum, inkl. Ursachenanalyse bei Auffälligkeiten
- die Node-Auslastung (CPU/Memory) über den Zeitraum, untersuche die Ursache für Auffälligkeiten

Alle servicebezogenen Treffer nach Namespace/Service gruppieren, da bei der OpenTelemetry-Demo mehrere Microservices gleichzeitig betroffen sein können.

### 3. OpenTelemetry-MCP: Traces abfragen

Ermittle mit den verfügbaren Tools folgendes:
- allgemein dokumentierte Fehler in den Traces und Logs, ordne diese dem Service zu und untersuche die Ursache
- untersuche alle Pods nach Auffälligkeiten in den Traces, z. B. CrashLoopBackOff, OOMKilled, Restarts, Pending/Failed

### 4. Korrelation

Kubernetes-Events zeitlich mit den Metrik-/Log-Auffälligkeiten abgleichen: Trat bestimmte Ereignisse zur gleichen Zeit auf und stehen in Verbindung miteinander? Nur Korrelationen aufnehmen, die durch beide Quellen gestützt sind – reine Vermutungen als solche kennzeichnen.

### 5. Kritikalität einstufen

Nachvollziehbare Einstufung verwenden:

- **Kritisch**: Node `NotReady`, Pod-Crash-Loop mit mehreren Restarts, Auslastung dauerhaft > 90 %, mehrere `ERROR`-Traces
- **Auffällig**: einzelne Restarts, kurzfristige Auslastungsspitzen, vereinzelte Fehler-Logs ohne Wiederholung
- **Unauffällig**: keine Warning-Events, Auslastung im Normalbereich, keine Fehler-Logs
- **Konsistenz innerhalb des Berichts:** Bei mehreren ähnlichen Befunden im selben Bericht (z. B. zwei Pods mit Restarts) müssen diese bei vergleichbaren Werten auch gleich eingestuft werden. 
**Begründungspflicht:** Jede Einstufung muss den konkreten Messwert nennen, der dazu geführt hat

## Berichtsformat

Der Bericht wird als strukturiertes Markdown-Dokument ausgegeben:

```markdown
# Cluster-Gesundheitsbericht: <Cluster-Name>
Zeitraum: <Start> – <Ende> (GMT+2) (MESZ/MEZ je nach Jahreszeit)
Gesamteinschätzung: Kritisch / Auffällig / Unauffällig

## 1. Zusammenfassung
2–3 Sätze: Kernaussage, ob kritische Vorfälle vorlagen und welche Services/Nodes betroffen waren.

## 2. Node-Auslastung
Tabelle: Node | Ø CPU % | Peak CPU % | Ø Mem % | Peak Mem % | Conditions
(Peak-Zeitpunkte angeben, falls > 85 %)

## 3. Kernbefunde/Auffälligkeiten 
Tabelle: Zeitpunkt | Typ | Objekt (Pod/Node) | Ursache | Namespace | Anzahl Restarts | Nachricht
darunter zählen auch: 
- Auffällige Traces (Service-Kette, Fehlerursache, Zeitpunkt), gleichartige Fehler gruppieren
- Relevante Log-Auszüge (Severity, Service, gekürzte Nachricht)
- **Sortierung: Kritisch vor Auffällig vor Unauffällig.** Unauffällige Einzelbefunde NICHT in dieser Tabelle auflisten, sondern nur summarisch erwähnen

## 4. Korrelierte Vorfälle
Für jeden identifizierten Vorfall: Ursache-Wirkungs-Kette in 1–2 Sätzen (z. B. "Memory-Peak auf Node X um 14:32 GMT+2 korreliert mit OOMKilled-Event für Pod Y im Namespace Z").

## 5. Empfehlung
Kurze, konkrete Handlungsempfehlung (z. B. Ressourcen-Limits anpassen, HPA prüfen, betroffenen Service untersuchen). Keine Empfehlung erzwingen, wenn der Zustand unauffällig war.
```

## Wichtige Prinzipien

- **OpenTelemetry-Demo Daten analysieren**: vernachlässige die Pods von LitmusChaos, da diese bewusst Fehler erzeugen und nicht Teil der eigentlichen Applikation sind.
- **Rauschen von Logs**: Log-Auszüge auf die relevanten Zeilen kürzen, um die Lesbarkeit zu erhöhen.
**Zeitzonen:** Alle Rohdaten aus Kubernetes/OpenTelemetry liegen in UTC vor. JEDER Zeitstempel, der im finalen Bericht erscheint, muss vor der Ausgabe explizit von UTC nach GMT+2 umgerechnet werden (UTC + 2h Sommerzeit / + 1h Winterzeit). 
