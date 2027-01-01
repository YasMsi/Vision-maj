# Vision

Toutes les versions de Vision, avec les appareils sur lesquels chacune s'installe et le guide pas à pas.

Vision est un lecteur : l'app ne contient aucune chaîne ni aucun abonnement. Il faut donc avoir déjà le tien.

## Quelle version pour mon appareil ?

| Mon appareil | Version | Télécharger | Guide |
|---|---|---|---|
| Mac avec puce Apple (M1, M2, M3…) | MK1 | [Vision-Mac.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Mac.zip) | [Étapes](#mk1--mac-avec-puce-apple) |
| Mac avec puce Intel | MK1 macOS 12 | [Vision-Mac-macOS12.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Mac-macOS12.zip) | [Étapes](#mk1-macos-12--mac-avec-puce-intel) |
| Boîtier ou télé Android TV / Google TV | MK2 | [Vision-TV.apk](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-TV.apk) ou [installateur pour Mac](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-TV-Mac.zip) | [Étapes](#mk2--android-tv-et-google-tv) |
| Télé Samsung de 2019 ou plus récente | MK3 | [Vision-Samsung.wgt](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Samsung.wgt) | [Étapes](#mk3--télés-samsung) |
| iPhone | MK4 | [Vision-MK4.ipa](https://github.com/YasMsi/Vision-maj/raw/main/iphone-ipad/Vision-MK4.ipa) | [Étapes](#mk4-et-mk6--iphone-et-ipad) |
| iPad | MK6 | [Vision-MK6.ipa](https://github.com/YasMsi/Vision-maj/raw/main/iphone-ipad/Vision-MK6.ipa) | [Étapes](#mk4-et-mk6--iphone-et-ipad) |

**Tu ne connais pas la puce de ton Mac ?** Menu Apple, en haut à gauche > À propos de ce Mac. « Puce Apple M… » : prends la MK1. « Processeur Intel » : prends la MK1 macOS 12.

---

## MK1 : Mac avec puce Apple

**Il faut :** un Mac M1 ou plus récent, avec macOS 13 ou plus récent. Ne marche pas sur les Mac avec puce Intel.

1. Télécharge [Vision-Mac.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Mac.zip).
2. Ouvre le dossier Téléchargements et double-clique sur le zip. L'app **Vision** apparaît à côté.
3. Glisse **Vision** dans le dossier **Applications**.
4. Ouvre Vision. La première fois, le Mac la bloque : c'est normal, l'app ne vient pas de l'App Store. Ferme le message.
5. Va dans **Réglages Système > Confidentialité et sécurité**, descends tout en bas et clique sur **Ouvrir quand même**. Confirme avec ton mot de passe ou Touch ID.
6. Si le Mac demande l'accès au **réseau local**, réponds **Autoriser** : ça sert à partager tes profils avec tes autres appareils et à envoyer une vidéo sur la télé.
7. Connecte ton abonnement ([voir plus bas](#premier-lancement)).

**Mises à jour :** Vision les propose toute seule. Tes profils et réglages restent en place.

## MK1 macOS 12 : Mac avec puce Intel

**Il faut :** un Mac Intel avec macOS 12 ou plus récent. Testé sur un MacBook Air 2017 avec macOS 12.7.3.

1. Télécharge [Vision-Mac-macOS12.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Mac-macOS12.zip).
2. Double-clique sur le zip, puis glisse **Vision** dans le dossier **Applications**.
3. Dans Applications, fais un **clic droit** sur Vision (ou Ctrl + clic), choisis **Ouvrir**, puis encore **Ouvrir**. C'est à faire une seule fois.
4. Si tu n'as pas ce bouton : **Confidentialité et sécurité** (ou **Sécurité et confidentialité > Général** sur macOS 12), puis **Ouvrir quand même**.
5. Connecte ton abonnement ([voir plus bas](#premier-lancement)).

**Mises à jour :** proposées dans l'app.

## MK2 : Android TV et Google TV

**Il faut :** un boîtier ou une télé Android TV ou Google TV, avec Android 9 ou plus récent.

- **Testé sur :** Xiaomi TV Box S (2e génération).
- **Devrait marcher sur :** les autres boîtiers Xiaomi récents, Chromecast avec Google TV, Nvidia Shield, les télés Sony, TCL et Philips sous Android TV ou Google TV.
- **Ne marche pas sur :** Apple TV, Roku, les télés Samsung et LG, et les Fire TV Stick récentes qui n'acceptent pas les apps Android.

### Avec un Mac (le plus simple)

Compte 10 minutes la première fois. Aucun câble : le Mac et la box doivent être sur le **même Wi-Fi**. Selon ta box, un mot peut changer.

1. **Sur la box**, ouvre l'engrenage en haut à droite, puis **Paramètres > Système > À propos**.
2. Descends sur **Build Android TV** et appuie **7 fois sur OK**, jusqu'au message « Vous êtes désormais développeur ». Ça ajoute seulement un menu.
3. Reviens en arrière, ouvre **Système > Options pour les développeurs** et active **Débogage USB**.
4. **Sur le Mac**, télécharge [Vision-TV-Mac.zip](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-TV-Mac.zip), double-clique dessus, puis ouvre **Installer Vision TV**.
5. Si le Mac le bloque : **Réglages Système > Confidentialité et sécurité > Ouvrir quand même**. S'il demande l'accès au réseau local, réponds **Autoriser**.
6. L'installateur cherche ta box. **Sur la télé**, une question apparaît : coche **Toujours autoriser**, puis **Autoriser**.
7. Vision s'ouvre sur la télé. Scanne le code affiché avec ton téléphone pour taper tes accès dessus : c'est plus rapide qu'à la télécommande.

Un guide illustré (`Guide.pdf`) est dans le zip.

### Avec une clé USB (sans Mac)

1. Télécharge [Vision-TV.apk](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-TV.apk) sur un ordinateur et copie-le sur une clé USB.
2. Branche la clé sur la box.
3. Ouvre le fichier avec une app de fichiers, et accepte l'installation d'apps de source inconnue.

### Si ça bloque

- **L'installateur ne trouve pas la box :** vérifie que le Mac et la box sont sur le même Wi-Fi et coupe le VPN du Mac. Sinon, lis l'adresse IP dans **À propos > État** sur la box et tape-la dans l'installateur.
- **Toujours rien :** désactive puis réactive **Débogage USB**, ou active **Débogage sans fil > Associer avec un code** et clique sur **J'ai un code** dans l'installateur.

**Mises à jour :** proposées dans l'app.

## MK3 : télés Samsung

**Il faut :** une télé Samsung de 2019 ou plus récente (Tizen 5.0 ou plus), un ordinateur sur le **même réseau** que la télé, et un compte Samsung. Testé sur une UE43RU7020W (2019). Ne marche pas sur les télés de 2018 et avant.

C'est la version la plus longue à installer. Compte une vingtaine de minutes.

**Sur l'ordinateur**

1. Télécharge [Vision-Samsung.wgt](https://github.com/YasMsi/Vision-maj/releases/latest/download/Vision-Samsung.wgt).
2. Télécharge et installe l'outil gratuit [Apps2Samsung](https://github.com/Apps2Samsung/Apps2Samsung/releases), pour Mac, Windows ou Linux.
3. Note l'adresse IP de l'ordinateur. **Mac :** Réglages Système > Wi-Fi > Détails. **Windows :** Paramètres > Réseau et Internet > propriétés du réseau, ligne IPv4. Elle ressemble à `192.168.1.20`.

**Sur la télé**

4. Appuie sur la touche **Maison**, puis ouvre **Apps**.
5. Tape **12345** sur la télécommande. Sans chiffres sur la télécommande, appuie sur la touche **123** et tape-les à l'écran.
6. Mets **Developer mode** sur **On**, écris l'adresse IP de **l'ordinateur** (pas celle de la télé) et valide.
7. Éteins complètement la télé et rallume-la. Si ça ne suffit pas, débranche-la 15 secondes.

**De retour sur l'ordinateur**

8. Ouvre Apps2Samsung et laisse-le trouver ta télé, ou tape son adresse IP (sur la télé : Paramètres > Général > Réseau > État du réseau).
9. Choisis d'installer **ton propre fichier** `.wgt` et sélectionne `Vision-Samsung.wgt`.
10. La première fois, connecte-toi à ton compte Samsung dans la page qui s'ouvre : ça crée l'autorisation pour ta télé.
11. Lance l'installation. Vision apparaît ensuite dans **Apps** sur la télé.

**Si ça bloque**

- **Télé introuvable :** elle doit être allumée, sur le même réseau, et l'adresse IP du mode développeur doit être celle de l'ordinateur. Elle peut changer d'un jour à l'autre.
- **L'adresse s'affiche à l'envers sur la télé** (`20.1.168.192`) : refais l'étape 6 en la tapant à l'envers.
- **Erreur de certificat :** une version installée autrement est déjà là. Supprime-la sur la télé, puis recommence.

**Mises à jour :** refais les étapes 1 et 8 à 11, par-dessus l'ancienne version. Chaque télé doit être autorisée séparément.

## MK4 et MK6 : iPhone et iPad

**Il faut :** un iPhone avec iOS 15 ou un iPad avec iPadOS 15, ou plus récent, un Mac ou un PC Windows, un câble, et un compte Apple gratuit. Testé sur iPhone 12 et iPad 9.

> **À savoir avant :** avec un compte Apple gratuit, l'app s'arrête au bout de **7 jours** et il faut la réinstaller avec l'ordinateur. Un compte gratuit permet aussi 3 apps de ce genre au maximum. Ce sont des règles d'Apple.

**Sur l'ordinateur**

1. Télécharge le bon fichier : [Vision-MK4.ipa](https://github.com/YasMsi/Vision-maj/raw/main/iphone-ipad/Vision-MK4.ipa) pour **iPhone**, [Vision-MK6.ipa](https://github.com/YasMsi/Vision-maj/raw/main/iphone-ipad/Vision-MK6.ipa) pour **iPad**.
2. Installe l'outil gratuit [Sideloadly](https://sideloadly.io). **Sur Windows**, installe aussi iTunes depuis le site d'Apple, pas depuis le Microsoft Store.
3. Branche l'iPhone ou l'iPad avec le câble, déverrouille-le et touche **Se fier**.
4. Ouvre Sideloadly et choisis ton appareil en haut.
5. Glisse le fichier `.ipa` dans la fenêtre.
6. Écris l'adresse e-mail de ton compte Apple, clique sur **Start**, puis entre ton mot de passe et le code reçu s'il les demande. Si tu préfères, utilise un deuxième compte Apple créé pour ça.
7. Attends le message de fin. Ça peut prendre quelques minutes.

**Sur l'iPhone ou l'iPad**

8. **Réglages > Général > VPN et gestion de l'appareil** : touche ton compte, puis **Faire confiance**.
9. **Réglages > Confidentialité et sécurité > Mode développeur** (iOS 16 ou plus récent) : active-le. L'appareil redémarre, confirme ensuite.
10. Ouvre Vision et accepte l'accès au **réseau local**.

**Tous les 7 jours, ou pour une mise à jour :** refais les étapes 3 à 7 avec le **même compte Apple**, **par-dessus** l'app. Ne la supprime pas, sinon tu perds tes codes, tes profils et tes téléchargements.

**Si ça bloque**

- **« Développeur non approuvé » :** refais l'étape 8.
- **Le Mode développeur n'apparaît pas :** il se montre seulement après la première installation avec Sideloadly.
- **L'app ne s'ouvre plus :** les 7 jours sont passés, réinstalle-la par-dessus.

---

## Premier lancement

1. Choisis **Codes Xtream** (adresse du serveur, nom d'utilisateur, mot de passe) ou **Lien M3U**, selon ce que ton fournisseur t'a donné.
2. Crée ton profil : un prénom et une image.
3. Laisse le catalogue se charger avant de lancer une vidéo. Les notes des films arrivent un peu après.

- **Déjà Vision sur un autre appareil ?** Avec les mêmes codes et le même Wi-Fi, ouvre Vision sur les deux : tes profils, ta liste et tes reprises se partagent tout seuls.
- **Nombre d'écrans :** dans les Réglages, indique combien d'écrans ton abonnement permet en même temps. Au-delà, certains fournisseurs bloquent le compte.
- **Une vidéo ne se lance pas ?** N'insiste pas : attends une minute, puis réessaie une fois ou choisis une autre version.

Tes codes restent sur tes appareils. Ne les envoie à personne et cache-les sur tes captures d'écran.

---

`versions.json`, dans les fichiers de la version, sert aux mises à jour automatiques. Il n'y a pas besoin de le télécharger.
