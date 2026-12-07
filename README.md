# Ormuz : ports, navires et temps de retour des pétroliers / méthaniers

Notebook qui produit une page web (`ports_world_map.html`) avec :

- **une carte interactive (folium)** : les ports du monde, ceux d'Ormuz, du golfe Persique, de Bab el-Mandeb et de la mer Rouge, et les navires AIS (pétroliers, méthaniers, porte-conteneurs) au moment de la fermeture du détroit (28/02/2026) ;
- **un histogramme interactif (Bokeh)** : le **temps de retour** des pétroliers et méthaniers, c.-à-d. le temps mis pour aller d'Ormuz jusqu'à leur région de destination (Asie de l'Est, Asie du Sud, Europe…), **avant et après le 28/02/2026**. La région se choisit dans un menu déroulant.

Pour simplement **voir le résultat**, ouvrir `ports_world_map.html` dans un navigateur (connexion Internet nécessaire pour charger Bokeh).

## Fichiers

| Fichier | Rôle |
|---|---|
| `ormuz_tanker.ipynb` | le notebook : lecture des données, calculs, carte, graphique, écriture de la page |
| `ormuz_tanker_template.html` | template Jinja2 de la page (mise en page, titres, accolade DOM-TOM) |
| `ports_world_map.html` | la page produite par le notebook |

Le notebook et le template doivent rester **dans le même dossier** (le dossier lui-même peut être n'importe où).

## Lancer le notebook

1. Python 3.11 ou plus récent, puis installer les dépendances :
   ```
   pip install pandas numpy openpyxl geopandas folium bokeh jinja2 requests
   ```
2. Ouvrir `ormuz_tanker.ipynb` (VS Code ou Jupyter) et **tout exécuter**.
3. Ouvrir `ports_world_map.html`, écrit dans le dossier du notebook (la dernière cellule affiche son adresse).

**Premier lancement :** le notebook télécharge environ 200 Mo de données (voir ci-dessous) dans `cache_ais/` et `cache_ne/` ; compter quelques minutes. Les lancements suivants réutilisent le cache.
Si une cellule affiche « Figshare indisponible », le réseau bloque l'accès à figshare (proxy, certificat) : la carte n'aura pas de navires et l'histogramme sera vide.

## Données (téléchargées automatiquement)

| Données | Source |
|---|---|
| Ports du monde | `PORTS_monde.xlsx`, dépôt GitHub [magisAR9/JE-Ormuz](https://github.com/magisAR9/JE-Ormuz) (lu en local s'il est présent dans le dossier) |
| Positions AIS des navires | figshare (articles 34788252, 34788225, 34788243) |
| Escales des pétroliers (> 55 000 DWT) et méthaniers | figshare, escales IHS Maritime (articles 34995577, 34995589) |
| Pays et continents | [Natural Earth](https://www.naturalearthdata.com/) 1:50m |

## Méthode : le temps de retour

1. Chaque port reçoit une **région** selon sa position (jointure spatiale avec Natural Earth) : les continents, sauf l'Asie découpée en **Asie du Sud** (Inde, Pakistan…), **Asie de l'Est** (Chine, Japon, Corée + Asie du Sud-Est) et **Moyen-Orient**.
2. Pour chaque navire, les escales sont triées par date. Un **départ d'Ormuz** est le dernier port d'Ormuz (Ormuz / golfe d'Oman + golfe Persique) avant la sortie ; l'heure de départ est son `Sailed Time`.
3. Le **retour** se termine à la **première arrivée** (`Arrival Time`) dans un port qui a une région : c'est la région de destination, une seule par départ.
4. Les retours de moins de 3 jours sont exclus ; **il n'y a pas de plafond**, pour que les navires bloqués après le 28/02 restent visibles.
5. Avant / après : selon la date de départ d'Ormuz.

## Paramètres utiles (cellule 1 du notebook)

| Paramètre | Effet |
|---|---|
| `DATE_CRISE` | date de séparation avant / après (`"2026-02-28"`) |
| `MIN_JOURS`, `BIN_JOURS` | durée minimale d'un retour (3 j) et largeur des barres (1 j) |
| `SOUS_REGIONS_ASIE` | découpage de l'Asie (ex. séparer l'Asie du Sud-Est) |
| `ZONES`, `ZONES_ORMUZ` | rectangles des zones d'étude et zones qui forment « Ormuz » |
| `MODE`, `DATE_INSTANTANE` | navires affichés à un instant donné (`"instantane"`) ou animés (`"animation"`) |
| `TAILLE_MAX_MO`, `TELECHARGER_GROS_FICHIERS` | garde-fou sur la taille des téléchargements |

## Limites

- **DOM-TOM :** un territoire d'outre-mer prend la région de sa métropole (un port de Guyane ou de la Réunion compte en Europe), car Natural Earth ne fait qu'un seul pays.
- Les ports des escales sont retrouvés **par leur nom** (environ 90 % retrouvés) ; les autres (FPSO, terminaux absents de l'Excel) sont traversés sans compter comme destination.
- Les données s'arrêtent au 31/05/2026 : les navires partis peu avant n'ont pas encore de retour, donc les durées longues « après » sont sous-estimées.
- Après le 28/02, il y a très peu de retours vers les régions lointaines (Europe, Amériques) : leurs médianes « après » ne sont pas interprétables.
