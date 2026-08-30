HEV EISDISCO – Besucher-Website
================================

index.html + config.js sind die fertige mobile Besucher-Oberfläche.

Enthalten:
- Premium-Dark/Neon-Design
- kleiner Dual-Vinyl-Mixer
- Now Playing
- Song-Suche
- Birthday Room: nur Name + Song
- Live-Warteschlange
- Supabase Realtime
- Handy/Tablet/PC responsive

Die öffentliche Supabase Publishable/Anon-Key ist für das Frontend vorgesehen.
NIEMALS einen service_role Key in config.js eintragen.

Für echte Spotify-Suche: searchApi auf eine eigene Supabase Edge Function setzen.
Diese Funktion sollte Spotify serverseitig abfragen und z.B. {tracks:[...]} zurückgeben.
