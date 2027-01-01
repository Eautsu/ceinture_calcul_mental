# Générateurs de fiches de calcul mental — CE1

Deux générateurs de fiches d'entraînement au calcul mental pour le CE1,
pour une pratique **quotidienne, courte et mesurée**, dans l'esprit du
programme 2025 (cycle 2, BOEN du 31 octobre 2024) : le **générateur de
grilles** (l'entraînement de la classe, avec chrono) et le **générateur
de soutien** (la même notion en version adaptée, sans chrono, avec un
coup de pouce). Une fiche nouvelle à chaque clic, avec son corrigé.

Site en ligne : <https://eautsu.github.io/ceinture_calcul_mental/>

*Mise à jour du 1er janvier 2027 : programmation en 15 ceintures par familles de faits (la Violette passe au rang 10), trois entrées (par ceinture, par tables, par maisons du nombre), fiches des maisons du nombre, liens directs.*

---

## 🎯 Ce que vise le programme 2025, et comment les générateurs y répondent

Le programme de 2025 fait du calcul une priorité et distingue clairement deux
objets, chacun avec un repère de **fluence** pour la fin du CE1 :

| Ce que dit le programme | Repère fin CE1 | Réponse des générateurs |
|---|---|---|
| **Mémoriser des faits numériques** pour les restituer de façon quasi instantanée ; connaitre **dans les deux sens** les tables d'addition | 12 égalités en 1 minute | Tables et maisons du nombre travaillées dans les deux sens : j'ajoute, j'enlève, le nombre caché (table stricte, soustraction associée, terme manquant) |
| **Maîtriser des procédures de calcul mental** efficaces, progressivement automatisées, en s'appuyant sur la numération | 12 calculs en 3 minutes | Blocs « sans passage de dizaine », « avec passage », « mélange » ; une fiche par procédure (complément à la dizaine supérieure, passer la dizaine en avançant et en reculant, dizaines et centaines entières, + 9 / + 19 / + 29, somme et différence) ; coup de pouce qui explicite la procédure |
| Faits multiplicatifs usuels (doubles, moitiés, multiples de 25…), tables de multiplication, multiplier par 10, distributivité | 8 égalités en 1 minute | Doubles et moitiés (jusqu'à 15 et 30, puis dizaines et centaines), tables de multiplication, × 10, multiples de 25, 13 × 7 = 70 + 21 |
| Calculer sur le **champ numérique du CE1** (jusqu'à 1 000) | — | Option « nombres jusqu'à 999 » pour les tables et les fiches de passage de la dizaine |
| Pratique **régulière, ritualisée**, courte et fréquente | — | Fiches courtes, chronométrées par bloc, renouvelées à chaque clic |
| Pour les élèves qui en ont besoin : **réduire le nombre de calculs**, regrouper en APC, accorder un temps d'entraînement plus long | — | Générateur de soutien : 26 calculs, sans chrono, appuis visuels |

L'idée directrice : **on ne mesure pas seulement si c'est juste, mais si c'est
juste et rapide**. Un fait « su » est un fait disponible sans y penser, qui
libère la mémoire de travail pour raisonner, notamment en résolution de
problèmes.

---

## 🥋 Les 15 ceintures + et −

Une compétence par ceinture, rangées par familles de faits. Les ceintures
« je connais » sont des faits à restituer tout de suite ; les ceintures
« je calcule » sont des procédures.

| | Ceinture | Compétence | Sorte |
|---|---|---|---|
| 1 | Blanche | ± 1 et ± 10 | je connais |
| 2 | Jaune | ± 2 | je connais |
| 3 | Orange | Doubles et moitiés | je connais |
| 4 | Rose | Presque-doubles | je connais |
| 5 | Rouge | Les nombres avec 5 (5 + 3, 47 − 5) | je connais |
| 6 | Verte claire | Les maisons de 10 et de 9 | je connais |
| 7 | Verte | Passer la dizaine en avançant | je calcule |
| 8 | Verte foncée | Passer la dizaine en reculant | je calcule |
| 9 | Bleue | Les trios du pont : ajouter 3 à 7 en passant la dizaine | je connais |
| 10 | Violette | Les faits du retour : soustractions des tables | je connais |
| 11 | Bleue foncée | Dizaines et centaines entières | je calcule |
| 12 | Marron | + 8 et + 9 | je connais |
| 13 | Marron foncée | Ajouter 9, 19, 29 ; soustraire 9 | je calcule |
| 14 | Noire | Toute la table d'addition | je connais |
| 15 | Dorée | Somme et différence de deux nombres à deux chiffres | je calcule |

S'y ajoutent les 10 ceintures × (× Blanche à × Violette) : tables de
multiplication, × 10, moitiés étendues, multiples de 25, distributivité.

---

## ✨ Le générateur de grilles (`generateur_grilles.html`)

### Trois entrées

Le menu **« Apprentissage »** propose trois entrées :

1. **Par ceinture** (par défaut) : on choisit sa couleur et on ne voit que les
   fiches de cette ceinture, déjà réglées (table ou maisons). C'est l'entrée
   pour s'entraîner seul, à la maison par exemple.
2. **Par tables du nombre** : toutes les fiches, rangées par famille, avec le
   choix de la table N.
3. **Par maisons du nombre** : les fiches des maisons, de la maison choisie à
   la maison choisie (maisons du 3 au 20).

Les fiches qui ne dépendent pas des tables (doubles, moitiés, presque-doubles,
passage de la dizaine…) se trouvent dans les deux dernières entrées.

### Les types de fiches

Une cinquantaine de fiches, rangées par famille :

| Famille | Fiches |
|---|---|
| **Maisons du nombre** (on choisit les maisons, par exemple du 9 au 10) | Trois blocs : j'ajoute (3 + 7), j'enlève (10 − 3), le nombre caché (3 + … = 10, 10 = 3 + …) ; fiche trios sans chrono (je complète le trio, un trio et ses quatre calculs, je calcule) ; défi trios au sablier (3 × 20, je finis en vert) ; défi des faits (j'ajoute et le nombre caché) ; trios avec les grands nombres (26 + 4 : je regarde les unités) ; maisons des dizaines (20 + 10 = 30) ; aide-mémoire de tous les trios des maisons choisies ; défi vitesse en 3 manches. |
| **Tables d'addition et de soustraction** (on choisit la table N) | Table stricte (25 + 5, 5 + 25), terme manquant (25 + … = 30), soustraction associée (30 − 5) : 3 blocs de 20 + 20 + 32 calculs. Défis vitesse (3 manches de 18) et blocs uniques de 40 calculs (format type micetf), en additions, en soustractions ou mélangés. |
| **Faits par stratégie** | Presque-doubles ; les trios de 5 avec les grands nombres (47 − 5 : 7 − 5 = 2) ; faits avec passage, ajouter 3 à 7 (8 + 4, … + 6 = 13) ; + 8 et + 9 par compensation (9 + 6) ; soustractions des tables en pensant à l'addition (13 − 5 : 5 + … = 13) ; toute la table d'addition, dans les deux sens. |
| **Compléments et passage de la dizaine** | Compléments à 10 (7 + … = 10, 10 = 7 + …, 10 − 7) et son défi vitesse ; complément à la dizaine supérieure (65 + … = 70, 70 = 65 + …) ; passer la dizaine (38 + 5 = 40 + …, puis directement) et son défi, technique au choix ; complément avec passage (94 = 87 + …) ; sommes et différences avec passage (79 + 7, 23 − 6) ; complément à une dizaine quelconque (30 = 6 + …). |
| **Dizaines, centaines, 9 / 19 / 29, deux nombres** | Ajouter et soustraire des dizaines et des centaines entières (234 + 60, 765 − 200) ; ajouter 9, 19, 29 et soustraire 9 ; somme et différence de deux nombres à deux chiffres (34 + 25, 65 − 23). |
| **Doubles et moitiés** | Doubles, moitiés, mélange doubles et moitiés (un double n'est jamais voisin de sa moitié), défis vitesse ; le trio du double (7 + 7 = 14, 14 − 7 = 7, donc la moitié de 14 est 7) ; doubles et moitiés étendus (double de 35, moitié de 80, moitié de 600). |
| **Multiplication** | Tables de multiplication (bloc unique et défi vitesse), multiplier par 10, multiples de 25, produit par distributivité (13 × 4 = 40 + …). |
| **Enrichissement** (hors programme du CE1) | Compléments à 50 et à 100. |

**La case « Chrono »** imprime le temps de chaque bloc à côté de son titre
(pratique pour le sablier) ; décochée, la fiche se fait sans chrono, sans
compte à rebours à l'écran. **La case « Unités en gras »** met le chiffre des
unités en gras dans chaque nombre, pour aider au repérage ; elle ne change ni
les calculs ni le code de la fiche.

### Les choix pédagogiques et leurs raisons

**1. Une table se travaille « dans les deux sens ».**
Le programme demande de connaitre les tables d'addition dans les deux sens.
Savoir que 25 + 5 = 30 ne suffit pas : l'élève doit aussi retrouver le terme
manquant (25 + … = 30) et la différence (30 − 5). Les trois formes existent
pour chaque table, avec le même nombre de calculs et les mêmes durées, ce qui
rend les résultats comparables d'une forme à l'autre et révèle l'obstacle
précis (« il sait ajouter, mais pas encore chercher ce qui manque »).

**2. Les maisons du nombre : un trio, quatre calculs.**
Dans la maison du 10, le trio (10 ; 3 ; 7) donne d'un coup 3 + 7, 7 + 3,
10 − 3 et 10 − 7. Les fiches des maisons gardent toujours les trois blocs
j'ajoute, j'enlève, le nombre caché : l'élève apprend le trio, pas quatre
calculs séparés. Les grands nombres reprennent le même trio avec des dizaines
en plus (26 + 4 : 6 + 4 = 10, donc 30).

**3. Trois blocs : sans passage, avec passage, mélange.**
Le passage de la dizaine est la vraie difficulté du calcul mental au CE1 :
c'est là que la procédure (« je vais à la dizaine, puis j'ajoute le reste »)
doit être mobilisée. Séparer les deux situations permet d'abord de les
travailler pour elles-mêmes, puis de les mêler pour que l'élève reconnaisse
seul laquelle s'applique. Le diagnostic gagne aussi en finesse : un élève
rapide sans passage mais lent avec passage n'a pas besoin du même
entraînement qu'un élève lent partout.

**4. Un temps calculé, pas imposé au hasard.**
La durée de chaque bloc suit une règle unique : 4,5 secondes par calcul
(soit 40 calculs en 3 minutes), arrondie à la demi-minute ; 6 secondes en
soustraction, pour le nombre caché et pour les dizaines, centaines et
+ 9 / + 19 / + 29, plus coûteux ; 9 secondes pour la distributivité. Le chrono
se lance bloc par bloc. Un temps constant d'une fiche à l'autre permet de
comparer les séances entre elles et de calculer une **fluence** (calculs
justes par minute) directement lisible au regard des repères du programme.

**5. Des nombres variés, sans indice de position.**
Les nombres sont **dispersés sur toutes les dizaines** (le calcul ne doit pas
dépendre de « 20 + 5 » appris par cœur) et restent **inférieurs à 100** par
défaut ; l'option « nombres jusqu'à 999 » étend les tables et les fiches de
passage de la dizaine au champ numérique du CE1 (jusqu'à 1 000). Les formes
alternent (a + 5 et 5 + a ; trou à gauche et à droite) pour que l'élève lise
le calcul au lieu d'appliquer une routine de position, et travaille au
passage la commutativité.

**6. Du défi court pour la vitesse.**
Les défis vitesse (manches d'une minute) entraînent la restitution rapide des
faits, celle que mesure le repère « 12 en 1 minute ». Ils sont préconisés pour
les élèves que le chrono global d'une longue fiche met sous stress (voir
ci-dessous). Les blocs uniques de 40 calculs en 3 minutes (format type
micetf) mesurent la fluence sur un volume suffisant pour être fiable.

**7. Une procédure par fiche pour les compléments et le passage de la dizaine.**
Plutôt qu'une fiche qui mélange tout, chaque étape a sa fiche, dans l'ordre où
elle s'apprend : compléments à 10, puis complément à la dizaine supérieure,
puis passer la dizaine (d'abord en écrivant l'étape : 38 + 5 = 40 + …, puis
directement), puis le complément avec passage et la soustraction en reculant.
Un résultat faible désigne ainsi une seule étape à reprendre, et chaque
ceinture correspond à une seule compétence. Les écritures du programme sont
reprises, le signe « = » placé entre deux termes égaux, résultat à gauche
compris : 10 = 7 + …, 70 = 65 + ….

**8. Une correction immédiate, sans note.**
Sur écran, chaque bloc se vérifie seul. Le retour donne la **précision**
(acquis à partir de 95 %, en cours, non acquis) et, si le temps est respecté,
la **fluence**. Précision et vitesse restent séparées : un élève juste mais
lent et un élève rapide mais imprécis n'ont pas besoin de la même aide.

### ⏳ Le défi en classe : sablier et binôme

**Le déroulement**

1. Les élèves travaillent **par deux**, avec un **sablier d'une minute** et
   chacun sa fiche de défi.
2. Le premier élève calcule pendant que le second **gère le temps** :
   il retourne le sablier et dit « stop » quand il est vide.
3. On **échange les rôles** pour la manche suivante. L'élève qui vient de
   calculer **souffle** pendant qu'il tient le sablier : la manche d'une minute
   alterne effort et récupération, et la séance reste courte et rythmée.

**La règle importante : finir avec une autre couleur**

Au « stop », l'élève **ne s'arrête pas**. Il change de crayon (vert, par
exemple) et **termine les calculs de la manche sans pression de temps**.
Les défis des maisons du nombre impriment cette consigne et une ligne de
score : « Justes dans le temps : … / 20 · au total (vert) : … / 20 ».

Cette seconde couleur sépare deux informations sur la même fiche :

| Ce qui est écrit… | … montre |
|---|---|
| **Dans le temps** (première couleur) | l'**automatisation** : les faits disponibles sans y penser |
| **Après le stop** (en vert) | la **compréhension** : ce que l'élève sait faire quand il a le temps |

Un élève qui réussit tout en vert mais peu dans le temps **comprend** : il lui
faut de l'entraînement pour **automatiser**. Un élève qui se trompe aussi en
vert a besoin qu'on **reprenne la procédure**, pas d'aller plus vite. La
remédiation n'est pas la même, et la fiche le montre d'un coup d'œil.

**Cibler précisément les calculs à retravailler**

Le défi donne aussi la **liste des calculs ratés**, et c'est souvent elle qui
dit quoi travailler. Il suffit de regarder ce qu'ils ont en commun.

Exemple : un élève échoue sur 38 + 7, 27 + 8 et 58 + 7. Ce n'est pas « la
table de +7 » qui pose problème : ces trois calculs reposent tous sur le
même fait, **7 + 8 = 15** (8 + 7 et 7 + 8 dans les unités), et tous passent la
dizaine. L'aide ne consiste donc pas à refaire une fiche entière, mais à :

- revoir ce fait précis (presque-double : 7 + 7 = 14, donc 7 + 8 = 15) ;
- revoir la procédure de passage de la dizaine sur ces seuls cas
  (38 + 7 → 38 + 2 = 40, puis + 5 = 45) ;
- reprendre ensuite un défi ou un bloc « avec passage » de la même table pour
  vérifier que le fait est devenu disponible.

Ce regard sur les erreurs évite de faire retravailler à l'élève ce qu'il sait
déjà, et lui montre un objectif court et atteignable.

**Pourquoi le défi plutôt que le chrono global**

Pour certains élèves, une longue fiche sous un chrono unique est une source de
stress qui fait perdre ses moyens et abandonner la procédure apprise. Le défi
réduit l'enjeu : une minute seulement, un camarade qui tient le temps plutôt
que l'adulte, une pause à chaque manche, et la certitude de pouvoir finir en
vert. Il mesure la même chose, la vitesse de restitution, dans un cadre plus
rassurant.

---

## 🤝 Le générateur de soutien (`generateur_soutien.html`)

Le programme le dit explicitement : pour les élèves qui en ont besoin, on peut
**réduire le nombre de calculs**, les regrouper (en classe ou en APC) avec du
matériel, et leur laisser **plus de temps d'entraînement**. Le générateur de
soutien applique ces trois principes **sans changer la notion travaillée**.

### Ce qui change, et pourquoi

| Choix | Raison |
|---|---|
| **Mêmes notions** que le générateur de grilles, avec les mêmes trois entrées (par ceinture, par tables, par maisons du nombre) : maisons du nombre et trio caché dans les grands nombres (61 − 3 : 11 − 3), tables, faits par stratégie, compléments et passage de la dizaine, dizaines et centaines, 9 / 19 / 29, somme et différence, doubles et moitiés, tables de multiplication, × 10, multiples de 25, distributivité | L'élève aidé travaille la **même notion** que la classe, au même moment : le soutien n'est pas une voie parallèle, c'est la même marche avec une rampe. |
| **26 calculs** (8 + 8 + 10) au lieu de 60 à 72 | Réduire la quantité, comme le recommande le programme, pour que l'élève finisse sa fiche et vive une réussite. |
| **Sans chrono** | On construit d'abord la justesse ; la vitesse viendra quand la procédure est sûre. La pression du temps fait abandonner la procédure apprise au profit du comptage. |
| **Petits nombres d'abord** (résultat ≤ 20), puis nombres jusqu'à 29, 49 ou 99 au choix | La procédure se comprend sur des nombres simples avant de s'étendre ; le champ numérique s'élargit au rythme de l'élève. |
| **Écriture plus grande**, deux colonnes, plus d'espace | Moins de charge visuelle, repérage plus facile dans la grille. |
| **Coup de pouce** imprimé en haut de la fiche | La procédure enseignée est **explicitée et sous les yeux** (« je passe par la dizaine », « je regarde les unités », « je pense à l'addition », « je cherche le double caché »), avec des exemples **différents des calculs de la fiche** pour que l'élève applique la méthode au lieu de recopier. |
| **Le trio dessiné** dans le coup de pouce (le tout en haut, les deux parties en bas), avec ses 2 additions et ses 2 soustractions | Pour la soustraction, le terme manquant et les maisons : l'élève voit que 13 − 5 et 5 + … = 13 sont le même trio. |
| **Tableau des nombres** (dizaines grisées), ou **droite graduée** de 0 à 100 ou de 0 à 1 000 pour les compléments | Appui visuel pour avancer et reculer de 1 ou de 10, en lien avec le travail de numération. |
| **Chiffres en couleur** : unités en bleu, dizaines en rouge, centaines en vert | La valeur de chaque chiffre se voit : dans 47 + 30, seul le chiffre rouge change. La case « Couleurs » revient au noir pour une impression en noir et blanc. |
| **Étape écrite, en deux cases** (7 + 6 = 10 + … = … ; 47 + 9 = 57 − 1 = … ; 13 × 4 = 40 + … = …) | La procédure n'est plus dans la tête de l'élève mais sur la feuille : on voit à quelle étape il bloque. |
| **Schéma « droite et bonds »** (nombre de départ → dizaine suivante → nombre d'arrivée), avec un exemple résolu | Pour les compléments, le chemin par la dizaine (puis par la centaine) est dessiné : 64 → 70 (+ 6) → 100 (+ 30), donc + 36. |
| Coup de pouce et tableau **se décochent** | Les aides se retirent progressivement, jusqu'à la fiche ordinaire. |

### Trois niveaux d'aide pour une même notion

1. **Soutien complet** : coup de pouce + tableau des nombres (ou droite et bonds), petits nombres.
2. **Soutien allégé** : coup de pouce seul, nombres jusqu'à 49.
3. **Retour à la fiche de la classe** (générateur de grilles), d'abord sans
   chrono, puis avec.

---

## 👩‍🏫 Mode d'emploi

1. Choisir l'entrée (« Apprentissage » : par ceinture, par tables, par
   maisons du nombre), puis la ceinture, le type de fiche et la table (N) ou
   les maisons, puis « Générer ». Dans le générateur de grilles, cocher ou non
   « Chrono » et « Unités en gras » ; régler au besoin « Nombres jusqu'à »
   (99 ou 999).
2. Cocher « Corrigé » pour afficher les réponses.
3. Imprimer, ou télécharger en HTML ou en PDF.
   Chaque fiche porte un **code**, imprimé en haut à droite et repris dans le
   nom du fichier. Exemples : `TM5-48213` (terme manquant, table de 5,
   tirage 48213) ; `TM5-999-48213` (avec les nombres jusqu'à 999) ;
   `MDN910-48213` (maisons du 9 et du 10) ; `STM5-49-48213` (fiche de soutien,
   nombres jusqu'à 49).
   Retaper ce code dans « Code fiche » → « Retrouver » refait **exactement la
   même fiche** (pour la redonner plus tard et comparer, ou la donner à un autre
   groupe). « Fiche du jour » donne la même fiche à tout le monde le même jour.
4. Sur écran : démarrer le chrono du bloc (générateur de grilles), puis
   « Vérifier ».

### 🔗 Ouvrir un générateur directement sur une ceinture ou une fiche

Un lien peut ouvrir le générateur déjà réglé (pour un site de classe, l'ENT ou
un QR code) :

| Lien | Ce qu'il ouvre |
|---|---|
| `generateur_grilles.html?ceinture=violette` | La ceinture par le **nom de sa couleur** (sans accent, `_` pour l'espace : `verte_claire`, `bleue_foncee`, `marron_foncee`, `doree`). Forme à préférer : elle ne dépend pas de la numérotation. |
| `generateur_grilles.html?ceinture=10` | La ceinture par son numéro (ici la Violette, dans la programmation ci-dessus) |
| `generateur_grilles.html?ceinture=x3` | La 3e ceinture × (× Orange) |
| `generateur_grilles.html?mode=tables` ou `?mode=maisons&de=9&a=10` | Une des deux autres entrées ; `de` et `a` règlent les maisons |
| `generateur_grilles.html?type=passage_dizaine&n=10` | Une nouvelle fiche de ce type (`n` : la table ou le « jusqu'à ») |
| `generateur_grilles.html?code=TM5-48213` | Exactement cette fiche |
| `&chrono=0` · `&unites=gras` | Sans chrono · unités en gras (générateur de grilles) |

Les mêmes liens marchent avec `generateur_soutien.html` (avec `&max=29`, `49`,
`99` ou `999` pour les nombres).

**Attention aux anciens liens par numéro** : depuis janvier 2027, la Violette
passe du rang 13 au rang 10. Un ancien lien `?ceinture=13` ouvre maintenant la
Marron foncée. Les liens par nom de couleur ne changent pas.

---

## 🚀 Utiliser sans installation

Aucun compte, aucune installation, aucune donnée d'élève enregistrée (seul
un comptage anonyme des visites, sans cookie, via GoatCounter) : tout
fonctionne dans le navigateur.

- En ligne : <https://eautsu.github.io/ceinture_calcul_mental/>
- Hors ligne : télécharger les fichiers du dépôt et ouvrir `index.html`
  (l'export PDF demande une connexion pour charger la bibliothèque jsPDF ;
  « Imprimer → Enregistrer en PDF » fonctionne partout).

Les trois fichiers (`index.html`, `generateur_grilles.html`,
`generateur_soutien.html`) doivent rester dans le même dossier : le bouton
« maison » en bas à droite de chaque générateur renvoie vers `index.html`.

---

## 📚 Références

- Programme de mathématiques du cycle 2, arrêté du 22 octobre 2024,
  BOEN n° 41 du 31 octobre 2024 (applicable en CE1 à la rentrée 2025).
- Éduscol, *Mathématiques — Livret d'accompagnement de programme, cycle 2*
  (2025) : <https://eduscol.education.fr/document/67770/download>
  (automatisation des tâches élémentaires, faits numériques restitués de façon
  instantanée, pratique ritualisée, différenciation).
- Repères de fluence du programme repris dans la présentation de circonscription
  « Programme cycle 2 — mathématiques » (IEN Avion, 2025) :
  <https://ienavion.etab.ac-lille.fr/files/2025/04/2-Diapo-C2-Partie-Maths-1.pdf>

---

## ⚖️ Licence

© 2026-2027 Eautsu. Contenu pédagogique et pages : **CC BY-NC-SA 4.0** — voir
`LICENSE` et `LICENSE-NOTICE.md`. Bibliothèque externe : jsPDF (MIT),
chargée via CDN.

## 📬 Signaler un problème

Les coquilles et idées d'amélioration sont bienvenues : ouvrir une *issue*
sur ce dépôt.
