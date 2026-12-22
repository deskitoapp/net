# Deskito Net: Scanner WiFi LAN

**Scanner réseau WiFi et LAN : carte des appareils, ports ouverts, ping et UPnP.**

Qui est connecté à votre Wi-Fi ? Pourquoi Internet est-il lent ? Quels ports le routeur a-t-il ouverts ? Deskito Net répond en quelques secondes sur une carte réseau vivante — sans compte, sans cloud et sans publicité.

Deskito Net est un scanner de réseau local et un outil de diagnostic Wi-Fi conçu pour être compris par tous et assez complet pour les techniciens et admins IT : il cartographie les appareils, vérifie les ports ouverts et explique chaque point simplement.

### Ce que vous voyez en 20 secondes

- Carte réseau en direct : le routeur au centre, chaque appareil regroupé par type, liens certains ou déduits, zoom fluide et mise en évidence des nouveaux appareils.
- Qui est sur le Wi-Fi et que voit-on : reconnaissance automatique (PC, téléphone, imprimante, caméra, domotique), ports ouverts et bannières de service.
- Points à vérifier : code couleur clair (bon à savoir / à vérifier) avec explication simple et action conseillée.
- Pourquoi ça ne marche pas ? : diagnostic Internet en 5 étapes jusqu'au web, indiquant précisément l'étape qui bloque.
- Miroir du routeur : inspection UPnP en lecture seule pour repérer ports exposés, double NAT, CGNAT et premiers sauts vers Internet.

### Outils réseau essentiels

- Ping en direct avec graphique de latence et gigue (jitter) pour repérer un Wi-Fi faible ou saturé.
- Tester une adresse : vérifiez si elle répond, quels ports sont ouverts et sa page web.
- Guide des ports : saisissez un numéro (ex. 3389, 445, 9100) pour connaître son usage.
- Wake-on-LAN pour réveiller un PC sur le réseau local.
- « C'est toi ? » : imprimez une page test pour identifier physiquement une imprimante.

### Changements, sites et rapports hors ligne

- Validez votre référence une fois : tout nouvel appareil, port ou règle routeur apparaît dans Changements.
- Coffre chiffré distinct par site (XChaCha20-Poly1305) avec clés protégées par le système.
- Export/import protégé par mot de passe (.deskitonet) et rapport HTML hors ligne autonome avec carte SVG, masquage des noms et mot de passe optionnel.

### Doux sur réseaux sensibles et industriels

- Mode prudent : analyses plus lentes et discrètes avec peu de connexions simultanées.
- Lentille industrielle optionnelle (lecture seule) : identifie automates et équipements Modbus, Siemens S7, EtherNet/IP, OPC UA, BACnet et MQTT sans jamais écrire ni modifier.

### Questions fréquentes

**Deskito Net envoie-t-il mes données réseau dans le cloud ?**
Non. Aucun compte, aucun cloud, aucun suivi. Seules les deux dernières étapes du test Internet sortent vers la cible choisie.

**L'application demande-t-elle la localisation GPS ?**
Non. Android masque les adresses MAC tierces ; Deskito Net identifie les appareils via noms, ports et services sans permission intrusive.

**Puis-je analyser n'importe quel réseau ?**
Non : analysez uniquement vos propres réseaux ou ceux avec autorisation explicite.

Fait partie de la suite Deskito (deskito.app) : des apps essentielles, locales et hors ligne sans compte. Gratuit pour un usage personnel et éducatif. Confidentialité : https://deskito.app/en/privacy/net

---

**Télécharger Deskito Net:** [Windows](https://github.com/deskitoapp/net/releases/latest)

[www.deskito.app](https://www.deskito.app/fr/net) · [English](../../README.md)
