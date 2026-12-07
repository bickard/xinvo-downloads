# Bickard Xinvo Downloads

Die Download-Bereitstellung der bickard GmbH für **Xinvo**: Conformance-Definitionen, Installer und Dokumentation.

<!-- Bilder für diese README im Ordner images/ ablegen und hier
     referenzieren, z.B.:

     ![Conformance-Update](images/conformance-update.png)
-->

## Conformance-Definitionen

Eine Conformance-Definition (`.cfrm`) ist ein **signiertes Paket**, das alles trägt, was die Anwendung braucht, um Dokumente einer Norm zuzuordnen und zu prüfen: die Datenpolice (Businessterme, Kardinalitäten, Codelisten), die Prüfung (XSLT-Validierung mit den Regeln der Norm) sowie die XSLT- und Codedb-Dateien der Norm. Jedes Paket ist von der bickard GmbH **RSA-signiert** (SHA-256/PSS) — die Xinvo-Anwendungen verifizieren die Signatur und übernehmen nur unverfälschte Pakete.

Die Standardvorlagen (`.xint`) sind **in die Anwendung eingebettet** — sie werden nicht separat zum Download angeboten.

### Neueste Versionen

Der Feed führt je Profil immer nur die **neueste Version** — ältere Releases werden aus dem Angebot entfernt. Die Version ist hier aufgeschlüsselt:

| Profil | Standards | Release | Download |
|--------|-----------|---------|----------|
| BASIC | ZUGFeRD 2.5.2 · Factur-X 1.09.2 · BASIC | 261201.R1 | [basic.cfrm](<conformance/ZF.FX/basic.cfrm>) |
| EN 16931 | ZUGFeRD 2.5.2 · Factur-X 1.09.2 · EN 16931 | 261201.R1 | [en16931.cfrm](<conformance/ZF.FX/en16931.cfrm>) |
| EXTENDED | ZUGFeRD 2.5.2 · Factur-X 1.09.2 · EXTENDED | 261201.R1 | [extended.cfrm](<conformance/ZF.FX/extended.cfrm>) |
| EXTENDED-CTC-FR | ZUGFeRD 2.5.2 · Factur-X 1.09.2 · EXTENDED-CTC-FR | 261201.R1 | [extended-ctc-fr.cfrm](<conformance/ZF.FX/extended-ctc-fr.cfrm>) |
| EXTENDED-B2B-FR | ZUGFeRD 2.5.2 · Factur-X 1.09.2 · EXTENDED-B2B-FR | 261201.R1 | [extended-b2b-fr.cfrm](<conformance/ZF.FX/extended-b2b-fr.cfrm>) |

### Alles-in-einem-Paket

Das **Gesamtpaket** [all.xinpkg](<conformance/ZF.FX/all.xinpkg>) bündelt alle Conformance-Definitionen der Version in einem Download — die Anwendung bietet es als App-Notification an, wenn Updates verfügbar sind.

### Installieren

**Über die Anwendung**: Die Anwendung benachrichtigt über verfügbare Updates und installiert sie auf Klick.

**Von Hand**: Die `.cfrm`-Datei in den Conformance-Ordner der Anwendung legen —

```
%LOCALAPPDATA%\Bickard\Xinvo\Conformance
```

— die Anwendung nimmt das Paket beim nächsten Start auf (die Signatur wird geprüft; ein ungültiges Paket wird gemeldet und ignoriert). Neuere Versionen bleiben neben älteren bestehen, ein Rollback auf eine ältere Release ist dadurch jederzeit möglich.

### Feed-Index

[`conformance/index.xml`](conformance/index.xml) listet **maschinenlesbar** alle angebotenen Definitionen — je `<package>`-Eintrag der Pfad, die Ident, die Release und die Standards; je Profil genau die neueste Version. Der `<bundle>`-Eintrag nennt das Alles-in-einem-Paket mit Release und Anzahl. Diese Datei ist die Datenquelle der Update-Prüfung der Anwendung.

### Verzeichnisse

| Ordner | Inhalt |
|--------|--------|
| `conformance/` | Die Conformance-Pakete (`.cfrm`), das Gesamtpaket (`.xinpkg`) und der Feed-Index (`index.xml`) |
| `images/` | Bilder für diese Seite und die Dokumentation |
