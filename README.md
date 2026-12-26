# Vision

Toutes les versions de Vision, avec les appareils sur lesquels chacune s'installe.

Vision est un lecteur : l'app ne contient aucune chaîne ni aucun abonnement.

## Quelle version pour mon appareil ?

| Mon appareil | Version | Télécharger |
|---|---|---|
| Mac avec puce Apple (M1, M2, M3…) | MK1 | [Vision-Mac.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Mac.zip) |
| Mac avec puce Intel | MK1 macOS 12 | [Vision-Mac-macOS12.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Mac-macOS12.zip) |
| Boîtier ou télé Android TV / Google TV | MK2 | [Vision-TV.apk](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-TV.apk) ou [installateur pour Mac](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-TV-Mac.zip) |
| Télé Samsung de 2019 ou plus récente | MK3 (en test) | [Vision-Samsung.wgt](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Samsung.wgt) |
| iPhone | MK4 | Bientôt |

---

## MK1 : Mac avec puce Apple

- **Il faut :** un Mac M1 ou plus récent, avec macOS 13 ou plus récent.
- **Ne marche pas sur :** les Mac avec puce Intel.
- **Installer :** ouvrir le zip, glisser Vision dans Applications, puis l'ouvrir. Si le Mac bloque l'app : Réglages Système > Confidentialité et sécurité > Ouvrir quand même.
- **Mises à jour :** proposées dans l'app.

## MK1 macOS 12 : Mac avec puce Intel

- **Il faut :** un Mac Intel avec macOS 12 ou plus récent.
- **Testé sur :** MacBook Air 2017, macOS 12.7.3.
- **Installer :** ouvrir le zip, glisser Vision dans Applications, puis clic droit > Ouvrir la première fois.
- **Mises à jour :** proposées dans l'app.

## MK2 : Android TV et Google TV

- **Il faut :** un boîtier ou une télé Android TV ou Google TV, avec Android 9 ou plus récent.
- **Testé sur :** Xiaomi TV Box S (2e génération).
- **Devrait marcher sur :** les autres boîtiers Xiaomi récents, Chromecast avec Google TV, Nvidia Shield, les télés Sony, TCL et Philips sous Android TV ou Google TV.
- **Ne marche pas sur :** Apple TV, Roku, les télés Samsung et LG, et les Fire TV Stick récentes qui n'acceptent pas les apps Android.
- **Installer :** le plus simple est l'installateur pour Mac, avec son guide pas à pas. Sinon, copier `Vision-TV.apk` sur l'appareil et l'ouvrir.
- **Mises à jour :** proposées dans l'app.

## MK3 : télés Samsung (en test)

- **Il faut :** une télé Samsung de 2019 ou plus récente (Tizen 5.0 ou plus).
- **Ne marche pas sur :** les télés Samsung de 2018 et avant.
- **Prévue pour :** Samsung UE43RU7020W. Pas encore testée sur une vraie télé.
- **Installer :** depuis un ordinateur, avec l'outil gratuit [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases). Chaque télé doit être autorisée séparément.
- **Mises à jour :** à refaire avec Apps2Samsung.

## MK4 : iPhone

Pas encore disponible.

---

`versions.json`, dans les fichiers de la version, sert aux mises à jour automatiques. Il n'y a pas besoin de le télécharger.
