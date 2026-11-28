# Handyvs 📻

Walkie-talkie con ubicación para amigos y familia. Se abre desde el navegador del celu (GitHub Pages), sin cuentas.

- Mantené apretado el botón para hablar; los demás te escuchan en vivo (~0,3 s de demora).
- Grupos con código secreto: la voz y las ubicaciones viajan cifradas (AES-256) con ese código.
- Ubicación: Siempre / Al hablar / Con botón / No — cada uno elige.
- Mapa con todos, distancia, batería, "Cómo llegar", timbre para llamar y repetir lo último que se dijo.

Usa servidores MQTT públicos (EMQX, HiveMQ, Mosquitto) como relé: solo ven datos cifrados.
