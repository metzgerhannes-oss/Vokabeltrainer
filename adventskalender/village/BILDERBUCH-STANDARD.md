# Verbindlicher Produktionsstandard Bilderbuchanimation

Maßgeblich: `BILDERBUCH-PRODUKTIONSPLAN.md` und `bilderbuch-plan.json` (24 konkrete Dorfmotive).

- Kulisse als eigenes unveränderliches Bild; Himmel, Berge, Häuser und Schneeboden werden niemals neu gezeichnet, interpoliert oder bewegt. Licht-/Wassereffekte separat maskieren.
- Bewegliche Figuren als transparente gemalte Posen oder tatsächlich getrennte artikulierte Ebenen; keine überlagerten Figurenbilder, Crossfades, ausgeschnittenen Kartenkopien oder einfachen Vektor-Ersatzfiguren. Schatten und Pupswolke separat auf transparentem Canvas.
- Zeitachse: Vorbereitung, kurzer Halt, Aktion, Reaktion, Auslauf; Geräusche an sichtbare Aktionen koppeln (Zielabweichung ≤ 0,10 s). 24-fps-Ausgabe ist kein Nachweis für 24 neu gezeichnete Posen/s.
- Erste Implementierung: Knut an Tag 16 und 22. 16 isolierte Originalposen, zeitlich individuell gesteuert; Pupsaufnahme bei 2,19 s in beiden Szenen, unterschiedliche Tonhöhe und Sprunghöhe. Beide verwenden eine feste Kulisse. Posen sind keine vollständige Blender-Skelettanimation. Restliche 22 Dorfanimationen noch nicht umgestellt.
- Prüfung: unveränderte Kulissenpixel außerhalb der beweglichen Ebenen, korrekte Anatomie, Bildränder, tatsächliche Posen, Timing, Wiedergabe, Wiederholung, Datumsfreigabe, Ton, mobile Darstellung; physische iPhone-Sicht-/Hörprüfung getrennt dokumentieren.
- Vor Freigabe der echten neuen Assets keine bestehende Szene durch eine schwächere Ersatzanimation ersetzen. Keine unnötigen Designvorschauen. Keine zusätzlichen Kosten. Kapitel-Filme und Dorfentdeckungen sind getrennte Szenensätze.
