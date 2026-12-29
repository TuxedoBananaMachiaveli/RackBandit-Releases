<img src="icone.png" width="128" alt="Icône de Rack Bandit : un raton laveur masqué">

**Français** · [English](README.en.md)

# Rack Bandit pour Mac

Le tableau de bord de vos services et une boîte à outils réseau, pour les gens qui ont un homelab.

**[Télécharger la dernière version](https://github.com/TuxedoBananaMachiaveli/RackBandit-Releases/releases)** : macOS 15 ou plus récent, Mac Apple Silicon ou Intel.

## Installation

1. Ouvrez le fichier `.dmg` téléchargé.
2. Glissez **Rack Bandit** dans **Applications**, puis lancez l'app.
3. Acceptez l'accès au **réseau local** : sans lui, l'app ne voit aucune machine.

L'app est signée et contrôlée par Apple (notarisation). Elle est en préversion : exportez une sauvegarde de temps en temps (Réglages → Données).

## Ce que l'app contacte

Vos services et vos réglages restent sur votre Mac. Certains outils font appel à des services extérieurs, qui voient alors votre adresse IP publique :

- **Speedtest :** le serveur que vous choisissez : Cloudflare par défaut, un serveur public LibreSpeed (Sharktech, Clouvider, Turris, GARR) ou le vôtre.
- **Qualité Internet :** les serveurs d'Apple, avec l'outil intégré à macOS.
- **Baies :** GitHub, pour télécharger la photo des équipements choisis dans le catalogue de marques. Vous pouvez la désactiver pour chaque équipement.
- **Mises à jour :** GitHub, une fois par jour, pour savoir si une nouvelle version existe. Vous pouvez couper cette recherche dans les Réglages.
- **Équipe (facultatif) :** le serveur Rack Bandit de votre entreprise et, si elle en utilise un, la page de connexion de son SSO. Ce serveur n'est pas encore distribué au public.
- **Installations (facultatif) :** Homebrew et GitHub.
- **Ping, itinéraire, DNS et ports :** les adresses que vous testez.
- **Domaine et audit complet avec un domaine :** Cert Spotter ou crt.sh, qui reçoivent aussi le nom de domaine cherché.

N'analysez que des réseaux et des domaines dont vous avez l'autorisation.

## Un problème, une idée ?

Écrivez-le dans [Issues](https://github.com/TuxedoBananaMachiaveli/RackBandit-Releases/issues). Cette page est publique : n'y mettez ni mot de passe, ni adresse privée, ni rapport de scan.

---

Ce dépôt ne contient que les versions à télécharger, pas le code source.
