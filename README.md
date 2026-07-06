# Coordinated Autonomous Drone Fleet

Projet réalisé dans le cadre du Master 1 à l'ISEN Brest.

## Description

Ce projet a pour objectif de développer une plateforme permettant de faire voler plusieurs drones Crazyflie de manière autonome en intérieur à l'aide du système de localisation Lighthouse.

L'objectif final est de réaliser une chorégraphie de drones destinée aux journées portes ouvertes de l'ISEN.

## Fonctionnalités

- Contrôle d'un drone Crazyflie
- Contrôle simultané de plusieurs drones
- Vol autonome avec scripts Python
- Localisation intérieure grâce au système Lighthouse V2
- Construction d'une cage de sécurité
- Supports de fixation conçus en impression 3D
- Documentation complète des procédures d'installation et de calibration

## Technologies

- Python
- Crazyflie-lib-python
- Crazyflie Client (cfclient)
- Bitcraze Firmware
- Lighthouse V2
- Crazyradio PA
- Impression 3D
- Linux

## Hardware

- Crazyflie 2.1
- Crazyradio PA
- SteamVR Lighthouse V2
- Batteries LiPo
- Cage de sécurité 2 × 2 × 2 m
- Supports imprimés en 3D

## Projet

```
.
├── scripts/
├── documentation/
├── firmware/
├── models/
├── images/
└── README.md
```

## Réalisations

### Construction de la cage

- Conception d'une cage de protection de 2 × 2 m
- Intégration d'un filet de sécurité
- Conception de supports imprimés en 3D
- Fabrication d'un quatrième poteau sur mesure

### Vol autonome

- Calibration du système Lighthouse
- Configuration du Crazyflie
- Développement de scripts Python
- Automatisation des séquences de vol

### Vol en flotte

- Synchronisation de plusieurs drones
- Coordination des trajectoires
- Préparation d'une chorégraphie
- Gestion de la sécurité des vols multiples

## Difficultés rencontrées

- Calibration complexe des capteurs
- Installation du système Lighthouse
- Réflexions infrarouges perturbant la localisation
- Autonomie limitée des batteries
- Contraintes d'accès au laboratoire

## Illustrations

- Cage de sécurité
<p align="center">
  <img src="cage.jpg" width="350">
</p>
- Crazyflie
<p align="center">
  <img src="drone.jpg" width="350">
</p>
- Lighthouse
<p align="center">
  <img src="lighthouse.jpg" width="350">
</p>
- Vol en flotte
<p align="center">
  <img src="flot.jpg" width="350">
</p>

## Auteur

**Mohamed Benzouine**
**Alexandre Gomas**

Master 1 - Robotique & Systèmes Embarqués

