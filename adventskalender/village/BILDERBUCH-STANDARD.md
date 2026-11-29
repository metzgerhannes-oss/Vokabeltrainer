# Verbindlicher Produktionsstandard Bilderbuchanimation

- Ein unveränderliches Hintergrundbild (Himmel, Berge, Häuser, Schnee) pro Szene. Es ist eine eigene feste IMG-Ebene und wird nie neu gezeichnet oder interpoliert.
- Figur als separate transparente Pose-Atlas-Ebene. Keine überlagerten Figurenbilder, kein Crossfade, keine Interpolation über die Landschaft. Schatten und Pupswolke separat auf transparentem Canvas.
- Erste Implementierung: Knut an Tag 16 und 22. 16 isolierte Originalposen, zeitlich individuell gesteuert; ruhige Endpose und Pupsaufnahme exakt bei 2,19 s in Tag 16. Tag 22 ohne Pups. Beide nutzen eine feste Kulisse. Posen sind keine vollständige Blender-Skelettanimation; der Rest der Dorfanimationen ist noch nicht auf diesen Standard umgestellt.
- Browser prüft unveränderte Kulissenpixel außerhalb der Figur, Wiedergabe/Wiederholung, Datumsfreigabe und Audio.
