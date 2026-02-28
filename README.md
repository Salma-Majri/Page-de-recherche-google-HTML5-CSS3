# TP3 Module Technologies Web et Web Sémantique
**Développé par **Majri Salma****

---
#  Page de recherche google - HTML/CSS

Ce projet est une reproduction de l'interface de recherche Google.
L'objectif était de pratiquer l'intégration de maquettes en utilisant uniquement **HTML5** et **CSS3**.

---

##  Aperçu du Projet

###  Interface Principale
Voici le rendu global de la page avec la barre de recherche et la barre de navigation.
![Capture d'écran de l'accueil](images/accueil.png)

###  Interaction : Menu Paramètres
Le menu s'affiche dynamiquement au-dessus du footer lors du survol de l'élément "Paramètres".
![Menu Paramètres ouvert](images/menu.png)

---

##  Fonctionnalités réalisées

### 1. Barre de Recherche (Search Box)
- **Design fidèle** : Utilisation de `box-shadow` pour l'effet de profondeur au survol.
- **Icônes intégrées** : Insertion du micro, de la caméra et de l'icône de recherche IA directement dans le champ.
- **Flexbox** : Alignement parfait des icônes et du texte.

### 2. Barre de Navigation (Navbar)
- Alignement à droite des liens (Gmail, Images) et des icônes de profil.
- Effets de survol (`hover`) sur les liens et les icônes circulaires.

### 3. Footer et Menu Dropdown
- **Positionnement fixe** : Le footer reste en bas de la page grâce à `position: fixed`.
- **Système de menu** : Implémentation d'un menu déroulant en CSS (`position: absolute` et `bottom: 110%`) qui s'affiche au survol de la souris.

---

##  Technologies utilisées

- **HTML5** : Structure sémantique du document.
- **CSS3** : 
    - Modèle de boîte (Padding, Margin, Borders).
    - Flexbox pour la mise en page.
    - Positionnement (Relative, Absolute, Fixed).
    - Effets de transition et d'ombre.

---

##  Structure des fichiers

- `google.html` : Contient tout le code HTML.
- `style.css` : Contient l'ensemble des règles de style.
- `images/` : Dossier regroupant les logos, icônes et captures d'écran.

---
