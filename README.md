# Clavier français pour macOS — « Français de France »

Une disposition AZERTY pour Mac, dérivée de la disposition **Français** d'Apple, pensée pour écrire un français correct sur le plan typographique sans effort : apostrophe courbe, euro, guillemets français, espaces insécables et exposants (1ᵉʳ, Mᵐᵉ, XIXᵉ) sont accessibles directement au clavier.

Tout le reste ne bouge pas : les lettres, les chiffres et la plupart des combinaisons restent à leur place habituelle.

## Points forts

- **Apostrophe typographique `’`** en accès direct sur la touche 4.
- **Symbole euro `€`** en accès direct sur la touche $.
- **Guillemets** : `« »`, `‹ ›` et `“ ”` sur des combinaisons faciles à retenir.
- **Espace fine insécable** (U+202F) avec ⌥ Espace, à placer avant `; : ! ?` et à l'intérieur des guillemets, et **espace insécable** avec ⇧⌥ Espace.
- **Tirets** : demi-cadratin `–` avec ⌥ -, cadratin `—` avec ⇧⌥ -.
- **Exposants** : touche morte sur Option + touche `^` (à droite du P) pour écrire 1ᵉʳ, 2ᵈ, Mᵐᵉ, Mˡˡᵉ, nᵒ, XIXᵉ, m², etc.
- **Majuscules accentuées** : en Verr. Maj, les touches é, è, ç, à et ù donnent É, È, Ç, À et Ù.

## Liste des raccourcis

| Raccourci | Caractère correspondant | Signification |
|---|---|---|
| ' | ’ | apostrophe courbe |
| ⌥ + ' | ' | apostrophe droite |
| ⌥ + barre d’espace | (invisible) | espace fine insécable |
| ⌥ + " | « | guillemet français ouvrant |
| ⌥ + ⇧ + " | » | guillemet français fermant |
| ⌥ + è | ‹ | guillemet français simple ouvrant |
| ⌥ + ⇧ + è | › | guillemet français simple fermant |
| ⌥ + x | × | croix de multiplication |
| ⌥ + ⇧ + x | 𝕏 | majuscule mathématique ajourée X |
| ⌥ + ⇧ + n | ≈ | valeur approchée |
| $ | € | euro |
| ⌥ + $ | $ | dollar |

## Différences avec la disposition « Français » d'Apple

| Touche | Combinaison | Apple | Français de France |
|---|---|---|---|
| 4 | seule | `'` | `’` |
| $ | seule | `$` | `€` |
| $ | ⌥ | `€` | `$` |
| 3 | ⌥ / ⇧⌥ | `“` / `”` | `«` / `»` |
| 7 | ⌥ / ⇧⌥ | `«` / `»` | `‹` / `›` |
| W | ⌥ / ⇧⌥ | `‹` / `›` | `“` / `”` |
| 4 | ⌥ / ⇧⌥ | `‘` / `’` | `'` / `‘` |
| - | ⌥ / ⇧⌥ | `—` / `–` | `–` / `—` |
| X | ⌥ / ⇧⌥ | `≈` / `⁄` | `×` / `𝕏` |
| N | ⇧⌥ | `ı` | `≈` |
| ^ | ⌥ | `ô` | touche morte « exposant » |
| Espace | ⌥ | espace insécable | espace fine insécable |
| Espace | ⇧⌥ | espace insécable | espace insécable |

Avec Verr. Maj activé, ces combinaisons donnent le même résultat, avec les lettres accentuées en capitales (par exemple Verr. Maj + ⌥ O donne `Œ`).

Les combinaisons ⌘⌥ (sans Maj ni Verr. Maj) restent celles d'Apple. Avec ⌘ seul, les touches 4 et $ donnent `’` et `€` au lieu de `'` et `$`.

## Touches mortes

Une touche morte ne tape rien seule : elle modifie le caractère tapé juste après. Suivie d'une espace, elle donne le signe lui-même (sauf la touche exposant).

| Touche morte | Combinaison | Exemples |
|---|---|---|
| Accent circonflexe | ^ | â ê î ô û |
| Tréma | ⇧ ^ | ä ë ï ö ü ÿ |
| Accent grave | ` (à gauche de Entrée) | à è ì ò ù |
| Accent aigu | ⇧⌥ 1 | á é í ó ú |
| Tilde | ⌥ N | ã õ ñ |
| **Exposant** | **Option + touche `^`** | ᵉ ʳ ᵐ ² ³ |

### Écrire en exposant

Appuyez sur Option (⌥) + la touche `^ ¨` située à droite du P, **relâchez**, puis tapez le caractère. Recommencez **avant chaque caractère** à mettre en exposant. Il ne s'agit pas de la touche Contrôle (⌃) :

| Pour obtenir | Tapez |
|---|---|
| 1ᵉʳ | `1`, ⌥+`^` puis `e`, ⌥+`^` puis `r` |
| 2ᵈ | `2`, ⌥+`^` puis `d` |
| Mᵐᵉ | `M`, ⌥+`^` puis `m`, ⌥+`^` puis `e` |
| XIXᵉ | `XIX`, ⌥+`^` puis `e` |
| nᵒ | `n`, ⌥+`^` puis `o` |
| m² | `m`, ⌥+`^` puis ⇧+`2` |

Disponibles : toutes les lettres sauf le *q* (il n'existe pas en exposant dans Unicode), les chiffres de 0 à 9 et les signes `+ - = ( )`. Une lettre majuscule donne le même exposant que la minuscule, ce qui permet de taper XIXᵉ en Verr. Maj.

Ces exposants sont des caractères Unicode et non une mise en forme : ils s'affichent partout (courriel, messagerie, web), mais leur hauteur peut légèrement varier d'une police à l'autre.

## Installation

1. Téléchargez ce dépôt et récupérez le dossier `Français de France.bundle`.
2. Copiez-le dans le dossier `Keyboard Layouts` de votre bibliothèque :
   - pour votre compte seulement : `~/Library/Keyboard Layouts/` (dans le Finder, menu **Aller** → **Aller au dossier…**) ;
   - pour tous les comptes du Mac : `/Library/Keyboard Layouts/`.
3. Fermez votre session, puis rouvrez-la.
4. Ouvrez **Réglages Système** → **Clavier** → **Méthodes de saisie** → **Modifier…**, cliquez sur **+**, choisissez **Français**, puis **Français de France**.
5. Sélectionnez la disposition dans le menu des méthodes de saisie de la barre des menus.

### Mise à jour

Remplacez l'ancien `Français de France.bundle` par le nouveau, puis fermez votre session et rouvrez-la.

Depuis la version 1.7, l'identifiant de la disposition a changé : après la mise à jour, ajoutez de nouveau « Français de France » dans les méthodes de saisie et retirez l'ancienne entrée si elle apparaît encore.

### Désinstallation

Retirez la disposition des méthodes de saisie, supprimez `Français de France.bundle` du dossier `Keyboard Layouts`, puis fermez votre session et rouvrez-la.

## Compatibilité

Conçue pour les claviers Apple AZERTY (format ISO, avec la touche `@ #` en haut à gauche et la touche `< >` à côté de la touche Maj gauche). Sur un autre type de clavier physique, certaines touches peuvent se trouver à un autre emplacement.

## Modifier la disposition

La disposition est un fichier `.keylayout` (XML) que l'on peut ouvrir et modifier avec [Ukelele](https://software.sil.org/ukelele/), l'éditeur de dispositions de clavier gratuit de SIL.

## Historique des versions

- **1.7**
  - Touche morte « exposant » sur Option + touche `^`.
  - Verr. Maj : `’` sur la touche 4 et `€` sur la touche $, comme sans Verr. Maj.
  - Verr. Maj + ⌥ : mêmes caractères qu'avec ⌥ seul, lettres accentuées en capitales.
  - Langue déclarée (français) et nouvel identifiant de disposition.
- **1.6** — `𝕏` sur ⇧⌥ X à la place de `⁄`.
- **1.5** — Espace fine insécable avec Verr. Maj + ⌥ Espace.
- **1.4** — Espace fine insécable avec ⌥ Espace.
- **1.3** — Nouveau nom : « Français de France ».
- **1.2** — « Français typographique » : `“ ”` sur ⌥ W, `×` sur ⌥ X, `≈` sur ⇧⌥ N, tirets `–` et `—` intervertis.
- **1.1** — `⁄` sur ⇧⌥ X.
- **1.0** — Première version, « Français – traditionnel ».

## Licence

Distribuée sous licence [GNU GPL v3](LICENSE).
