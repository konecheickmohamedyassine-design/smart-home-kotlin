# Smart Home - Exercice 3 (Kotlin)

Ce projet implémente un système domotique simple en Kotlin, utilisant les classes et objets, l'héritage, les constructeurs secondaires et les délégués de propriétés (`ReadWriteProperty`).

## Description

Le projet modélise :

- **`SmartDevice`** : classe de base abstraite représentant un appareil connecté générique.
- **`SmartTvDevice`** : une télévision connectée (volume, changement de chaîne).
- **`SmartLightDevice`** : une lampe connectée (luminosité).
- **`SmartHome`** : gère les appareils et s'assure que les actions ne sont exécutées que si l'appareil est allumé (`deviceStatus == "on"`).
- **`RangeRegulator`** : un délégué de propriété personnalisé qui limite une valeur entière (ex. volume, luminosité) à une plage définie (min/max).

## Fonctionnalités

- Affichage des informations d'un appareil (`printDeviceInfo()`)
- Augmentation / diminution du volume TV
- Changement de chaîne (suivante / précédente)
- Augmentation / diminution de la luminosité
- Comptage du nombre de fois où un appareil a été allumé (`deviceTurnOnCount`)
- Sécurité : toute action sur un appareil est ignorée si celui-ci n'est pas allumé

## Exécution

Le point d'entrée est la fonction `main()` dans `Main.kt`. Vous pouvez l'exécuter :

- Sur [Kotlin Playground](https://play.kotlinlang.org/)
- Dans IntelliJ IDEA ou Android Studio (clic droit → Run 'MainKt')

## Auteur

Koné Cheick Mohamed Yassine
