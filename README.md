# 👨‍👩‍👧 HOLM Family Card

[![HACS Custom](https://img.shields.io/badge/HACS-Custom-41BDF5.svg)](https://hacs.xyz/)
![Version](https://img.shields.io/github/v/release/kaaribou/holm-family-card)
![Home Assistant](https://img.shields.io/badge/Home%20Assistant-2025.1%2B-03a9f4)

🇫🇷 Français · [🇬🇧 English](README.en.md)

**Qui est où, en un coup d'œil : à la maison, en route, à l'école… avec la distance, le sens du trajet et la batterie du téléphone.**

HOLM Family Card affiche les membres de la famille à partir de leurs entités **`person`**. Pour chacun : un avatar entouré de sa couleur, le lieu et depuis quand, l'adresse, la source de la position (GPS ou Wi-Fi de la maison) et des pastilles distance / direction / batterie.

> ✨ **Zéro YAML.** On choisit les personnes dans l'éditeur visuel : batterie et adresse du téléphone (application Home Assistant) et capteurs de l'intégration **Proximité** sont **trouvés automatiquement**.

### En bref

- 🏠 **Résumé** : « 1 à la maison · 2 dehors ».
- 📍 **Lieu** : zone Home Assistant (Maison, École, Travail…), « En déplacement » avec l'adresse, depuis quelle heure.
- 🧭 **Proximité** : distance à la maison et sens du trajet (se rapproche, s'éloigne, arrivé).
- 📶 **Wi-Fi** : un téléphone connecté au Wi-Fi de la maison (traqueur du routeur) compte comme « à la maison », même si le GPS traîne.
- ⏱️ **Position trop ancienne** : au-delà d'un délai réglable, la carte n'affirme plus rien et affiche « Dernière position … il y a 5 h — suivi coupé ».
- 🔋 Batterie du téléphone (rouge sous 20 %), alerte si l'application ne répond plus.
- 👆 Un toucher ouvre la fiche de la personne (ou de la batterie).

![La famille](docs/images/famille.png)


### 🆕 Nouveautés de la 1.2.0

- 🏘️ **Plusieurs foyers** ([#1](https://github.com/kaaribou/holm-family-card/issues/1)) : un enfant adulte a son propre appartement ? Donnez-lui ses zones « chez soi » et décochez **Habite ici** : chez lui, il est « À la maison » ; chez vous, il est **« En visite »** et n'est plus compté « à la maison ». Voir [Plusieurs foyers](#plusieurs-foyers).

### Nouveautés de la 1.1.1

- 🔒 **Sécurité** : les noms des personnes, des zones, l'adresse du capteur de localisation, la photo, l'unité de distance, le titre et les entités sont maintenant échappés avant l'affichage, dans la carte comme dans l'éditeur. Une valeur contenant `<` ou `"` s'affiche telle quelle et ne peut plus exécuter de code. La couleur `color` de chaque personne est aussi vérifiée.

### Nouveautés de la 1.1.0

- 🌍 **La carte parle 8 langues** : français, anglais, allemand, espagnol, italien, néerlandais, portugais et polonais, éditeur compris. Elle suit la langue de votre profil Home Assistant (anglais si votre langue n'est pas traduite) ; l'option `language` permet d'en imposer une.

---

## Installation

### Avec HACS (recommandé)

1. Ouvrez **HACS** et recherchez **HOLM Family Card**.
2. Ouvrez la carte → **Télécharger**.
3. Rechargez la page (Ctrl + F5).

> Si la carte n'apparaît pas encore dans la recherche : HACS → menu ⋮ → **Dépôts personnalisés**, ajoutez `https://github.com/kaaribou/holm-family-card`, catégorie **Tableau de bord** (*Dashboard / Plugin*), puis reprenez à l'étape 1.

### Manuellement

1. Copiez `dist/holm-family-card.js` dans `config/www/community/holm-family-card/`.
2. **Paramètres → Tableaux de bord → ⋮ → Ressources → Ajouter** : `/local/community/holm-family-card/holm-family-card.js`, type **Module JavaScript**.
3. Rechargez la page.

---

## Utilisation

```yaml
type: custom:holm-family-card
title: La famille
persons:
  - entity: person.alice
  - entity: person.paul
    color: "#e05a8a"
    wifi: [device_tracker.telephone_paul_wifi]
  - person.emma
```

## Options

| Option | Description | Par défaut |
|---|---|---|
| `language` | Langue : `fr`, `en`, `de`, `es`, `it`, `nl`, `pt`, `pl` | celle du profil |
| `title` | Titre | `La famille` |
| `persons` | Liste des personnes (**obligatoire**) | — |
| `stale_hours` | Au-delà de ce délai (heures), la position GPS est considérée comme trop ancienne | `3` |
| `show_address` | Afficher l'adresse quand la personne est dehors | `true` |
| `home_zones` | Zones supplémentaires considérées comme « à la maison » pour tout le monde (nom de zone ou entité `zone.xxx`) | — |
| `show_frame` | Afficher le cadre de la carte | `true` |

Chaque personne accepte :

| Clé | Description |
|---|---|
| `entity` | Entité `person` (**obligatoire**) |
| `name` | Nom affiché |
| `color` | Couleur de l'anneau (sinon une couleur de la palette) : `#e05a8a`, `rgb(…)`, `hsl(…)`, `var(--ma-variable)` ou un nom de couleur ; une autre valeur est ignorée |
| `wifi` | Traqueurs Wi-Fi (routeur) du téléphone |
| `home_zones` | Zones « chez soi » propres à cette personne (nom ou entité `zone.xxx`), voir [Plusieurs foyers](#plusieurs-foyers) |
| `resident` | `false` si la personne n'habite pas cette maison (« En visite » quand elle y est) ; `true` par défaut |
| `battery`, `address`, `distance`, `direction` | Capteurs à utiliser si la détection automatique ne les trouve pas |

Les zones situées à moins de 250 m de la zone Maison sont aussi considérées comme « à la maison ».

## Plusieurs foyers

Tout le monde n'habite pas forcément sous le même toit : un enfant adulte a son appartement, un grand-parent passe souvent… Deux réglages facultatifs par personne (dans l'éditeur : **Zones « chez soi » de cette personne** et **Habite ici**) :

```yaml
persons:
  - entity: person.emma
  - entity: person.alex
  - entity: person.lucas
    home_zones: [zone.appartement_de_lucas]   # son logement à lui
    resident: false                           # n'habite pas cette maison
  - entity: person.julie
    resident: false
```

![Plusieurs foyers](docs/images/famille-visite.png)

| Élément | Ce qu'il indique |
|---|---|
| **À la maison** (texte vert, badge maison) | La personne est chez elle : dans cette maison pour un habitant, ou dans l'une de **ses** zones `home_zones` (Lucas dans son appartement). |
| Nom d'une zone (Alex : « Appartement de Lucas ») | Un autre membre dans ce logement : la zone n'est « chez soi » que pour Lucas. |
| **En visite** (texte violet, badge `mdi:home-account`) | Une personne avec `resident: false` se trouve dans **cette** maison (zone Maison, zones `home_zones` générales ou Wi-Fi). Son anneau garde sa couleur. |
| **x à la maison** (pastille verte) | Seulement les habitants présents dans cette maison. |
| **x en visite** (pastille violette) | Les visiteurs présents ; n'apparaît que s'il y en a au moins un. |
| **x dehors** (pastille turquoise) | Tous les autres, y compris une personne chez elle dans son propre logement. |

Sans ces réglages, la carte se comporte exactement comme avant.

## FAQ

| Problème | Solution |
|---|---|
| Pas de distance ni de direction | Ajoutez l'intégration **Proximité** (Paramètres → Appareils et services) en suivant les personnes voulues. |
| Pas de batterie ni d'adresse | Activez les capteurs « Niveau de batterie » et « Emplacement géocodé » de l'application Home Assistant du téléphone. |
| La nouvelle version ne s'affiche pas | Videz le cache (Ctrl + F5). |

---

## Un petit merci ?

La carte vous plaît ? Vous pouvez m'offrir une bière 🍺

[![Offrez-moi une bière](https://img.shields.io/badge/Offrez--moi_une_bi%C3%A8re-PayPal-0070ba?logo=paypal&logoColor=white)](https://paypal.me/kaaribou)

---

## Licence

Code : licence **MIT** — © kaaribou. Voir le [CHANGELOG](CHANGELOG.md).

Fait partie de la collection **HOLM** : [Carburant HOLM](https://github.com/kaaribou/carburant-holm) · [HOLM Navbar Card](https://github.com/kaaribou/holm-navbar-card) · [HOLM Music Card](https://github.com/kaaribou/holm-music-card) · [HOLM Sentinel Card](https://github.com/kaaribou/holm-sentinel-card).
