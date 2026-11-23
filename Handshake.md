Avant de pouvoir envoyer un message SysEx, le clavier M-Audio Code à besoin d'un handshake pour établir la communication. Cela permet de sécuriser la synchronisation entre l'appareil et le système. Sans le handshake, l'appareil ne répondra pas aux messages.
```
f0 00 01 05 7f 31 05 6d 00 01 01 f7     <- Handshake d'ouverture de communication
f0 7e 7f 06 01 f7                       <- Get SysEx ID
f0 00 01 05 7f 31 05 6d 00 01 00 f7     <- Handshake de fermeture de communication
...
```