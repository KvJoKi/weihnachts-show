# Weihnachts-Show

Ein Soundboard fürs Handy: Monster-Intro, Rückspulen, Weihnachtsmann, Joker-Antworten,
Hintergrundmusik und Lichtsteuerung für Soundcore-Glow-Lautsprecher (Web Serial über Bluetooth, Chrome auf Android).

Die Stimmen und das Drehbuch liegen verschlüsselt in `enc/` (AES-GCM, Schlüssel per PBKDF2 aus einem Passwort).
Die Seite fragt beim Öffnen nach dem Passwort und entschlüsselt alles im Browser.

Musik und Geräusche in `audio/` sind selbst synthetisiert („Jingle Bells“ ist gemeinfrei).
