# SubLab808

Eigenständiger, nativer 808-Bass-Synth für Cubase und andere VST3-Hosts auf macOS und Windows, Entwicklungsstand 1.4.0.
In der Plugin-Liste der DAW steht **SubLab808** unter **Sondheim**.
Die Kennungen für bestehende Projekte und die bisherigen Preset-Pfade bleiben erhalten.
Die Klangerzeugung ist neu implementiert und verwendet keine Binärdaten oder Samples von 808 Lab.
Das macOS-VST3 wird als Universal Binary mit nativen `arm64`- und `x86_64`-Slices
für macOS 11 oder neuer gebaut. Unter Windows entstehen getrennte `x64`- und
`ARM64EC`-Bundles. `ARM64EC` ist die native Windows-on-Arm-Ausprägung, die von
x64-/ARM64EC-Plug-in-Hosts geladen werden kann; ein klassisches `ARM64`-VST3 ist
mit diesen Hosts nicht ABI-kompatibel. Der ARM64EC-Build erfolgt nativ auf
Windows on Arm, damit JUCE die VST3-Metadaten mit seinem Zielsystem-Helper erzeugt.

## Lizenz und öffentliche Binärverteilung

Der eigene Projektcode und die 64 eigenen Factory-Presets stehen unter
[AGPL-3.0-only](LICENSE). Die Rechte daran wurden vom Projekteigentümer bestätigt.
Die JUCE-Module werden unter ihrer AGPLv3-Option verwendet; Drittanbieter behalten
ihre jeweiligen Lizenzen und Hinweise. Siehe [Drittanbieterhinweise](THIRD_PARTY_NOTICES.md).
Jeder neue öffentliche Binärrelease enthält ein reproduzierbares vollständiges
Source-ZIP mit dem exakten JUCE-Stand, Build-Skripten, Presets und SPDX-Inventar.
[Quellarchiv und Wiederaufbau](docs/SOURCE_RELEASE.md) beschreiben die Prüfung.

## Regler

- Decay: Ausklingzeit
- Release: Loslasszeit im Gate-Modus
- Pitch Punch: anfänglicher Pitch-Abfall in Halbtönen
- Pitch Decay: Dauer des Pitch-Abfalls
- Glide: Portamento zwischen MIDI-Noten; wird eine neue Note gespielt, während die vorige gehalten ist, gleitet die Tonhöhe ohne Neuauslösung (Legato)
- Tune: Stimmung in Halbtönen
- Body: zweite Harmonische für mehr Durchsetzung
- Click: kurzer Attack-Transient
- Drive: Sättigung
- Tone: Tiefpass
- Output: Ausgangspegel
- Velocity: Stärke der Anschlagdynamik
- One Shot: vollständiges Abspielen oder Gate-Steuerung über Note-Off

Pitch Bend wird mit einem Bereich von ±2 Halbtönen unterstützt.

Die Oberfläche ist skalierbar und enthält eine Ausgangspegelanzeige. Parameterzustände werden im Cubase-Projekt gespeichert.

## Render- und Click-Verhalten

Der Click verwendet eine feste pseudozufällige Sequenz. Ein vollständiger Soundreset
(`prepareToPlay`) beginnt diese Sequenz wieder am selben Seed. Auch ein erfolgreicher
Projekt-/State-Restore startet sie im nächsten konsistenten Audio-Block neu, ohne eine
noch klingende Stimme zusätzlich abzubrechen. Normale Note-Ons, Factory-Presetwechsel und
MIDI All Sound Off lassen die Sequenz innerhalb einer Performance weiterlaufen;
aufeinanderfolgende Anschläge dürfen daher unterschiedliche Click-Transienten haben.
Das Laden eines User-Presets über State-Restore beginnt die Click-Sequenz dagegen neu.

Identische MIDI-Daten, Parameter und Samplerate ergeben nach einem vollständigen
Render-Neustart dieselben Samples, auch bei Click > 0. Ein State speichert Parameter,
nicht die aktuelle Position einer klingenden Stimme oder die laufende Zufallsfolge.
Ein Host, der einen Bounce ohne Soundreset oder State-Restore erneut startet, kann
deshalb weiterhin einen anderen Click-Verlauf liefern.

Decay und Release werden auch dann geglättet, wenn gerade die jeweils andere
Envelope-Phase aktiv ist. Änderungen sind nach der 20-ms-Glättung für den nächsten
Phasenwechsel bereit und beginnen nicht erst beim Note-Off oder Retrigger zu wirken.

## Factory Presets

64 eigene Factory-Presets sind über Cubase oder den Preset-Browser erreichbar. Die bisherigen acht Sounds bleiben mit ihren ursprünglichen Programmnummern und Klangeinstellungen erhalten.


## Eigene Presets speichern

Den Preset-Namen anklicken, um den Browser mit Suche, Kategorien und Favoriten zu öffnen.
**Save** speichert Änderungen an einem eigenen Preset; **Save As** legt eine neue Variante mit Namen und Kategorie an.
Unter **More** stehen Umbenennen, Löschen, Import und Export bereit. `*` kennzeichnet ungespeicherte Änderungen.

Eigene Dateien liegen auf macOS unter `~/Library/Whykiki Audio/SubLab808/Presets`
und unter Windows in `%APPDATA%\Whykiki Audio\SubLab808\Presets`; sie verwenden
`.sublab808preset`. Factory-Sounds bleiben geschützt. Der DAW-Projektzustand enthält zusätzlich den aktuellen
Klang einschließlich ungespeicherter Änderungen und des eigenen Preset-Namens.

Siehe [Preset-Katalog](Presets/CATALOG.md) und [Umsetzungs- und Abnahmeplan](PRESET_PLAN.md).

## Native Updates

Die Schaltfläche **Updates...** verwendet je Plattform einen separaten nativen
Updater; Netzwerk und Installation laufen nie im Plug-in oder Audiothread. Details
zum macOS-Pfad stehen in [UPDATER.md](UPDATER.md). Der macOS-Updater akzeptiert
ausschließlich Pakete namens `SubLab808-MAJOR.MINOR.PATCH-macOS-universal.pkg`,
deren Plug-in und eingebetteter Helper jeweils exakt `arm64` und `x86_64`
enthalten. `scripts/package-release.sh Release` erstellt dazu aus einem frischen,
quellgebundenen Snapshot ein gleichnamiges PKG sowie
`SubLab808-MAJOR.MINOR.PATCH-macOS-universal-VST3.zip`, prüft beide entpackten
Payloads im VST3-Testhost und veröffentlicht keinen fehlgeschlagenen Kandidaten.

Ohne echte Developer-ID-Identitäten und Notary-Profil bleibt der macOS-Kandidat lokal:
Er ist ad-hoc signiert, der Installer unsigniert, und weder Notarisierung noch
Gatekeeper-Freigabe werden behauptet.

Windows besitzt getrennte x64- und ARM64EC-MSI-Pakete sowie einen nativen,
signaturgepinnten Updater. Die Verträge stehen in
[WINDOWS_INSTALLER.md](WINDOWS_INSTALLER.md) und
[WINDOWS_UPDATER.md](WINDOWS_UPDATER.md); der abgesicherte manuelle
Veröffentlichungsweg ist in [WINDOWS_RELEASE.md](WINDOWS_RELEASE.md) beschrieben.
CI baut, extrahiert und lädt beide
MSI-Nutzlasten nativ; seine Ausgaben tragen zwingend
`UNSIGNED-NOT-FOR-DISTRIBUTION`. Ein veröffentlichbarer Updater wird erst mit dem
echten aktuellen SHA-256-Fingerprint des Distributionszertifikats aktiviert; ein
optionaler, abweichender Next-Pin ermöglicht nur den dokumentierten
Zwei-Release-Zertifikatswechsel. Zertifikat,
RFC-3161-Zeitstempel und eine reale Cubase-/REAPER-Abnahme auf Windows bleiben
verpflichtende Release-Gates.
