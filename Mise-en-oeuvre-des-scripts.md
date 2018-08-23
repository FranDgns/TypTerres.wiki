# 1 Description de la structure des fichiers d’entrée

## 1.1- Extraction csv des fichiers DoneSol de l’étude : le datamart 

Il contient les informations contenues dans les tables : Ucs, Uts, L_ucs_uts, Strate, Strate_quant, Strate_qual sous forme horizontalisée. Nous avons donc une ligne par liaison uts-ucs et par strate (attention aux UTS qui sont affectées à plusieurs UCS, les informations les concernant sont répétées autant de fois qu’elles sont affectées
Attention les variables du datamart peuvent être présentes dans plusieurs colonnes si elles ont été renseignées par différentes méthodes.
NB : On préfèrera le datamart horizontalisé à l’import des n tables csv. La procédure de jointure étant déjà faite et sûre dans le datamart et les données horizontalisées seront plus faciles à manipuler ensuite.

## 1.2-  Fichier xls de jointure UTS/Strate-UTT 

Prérequis indispensable : ce fichier doit être fourni par la personne qui a réalisé la typologie
Ce fichier permet de rattacher les UTT et les couches définies avec  les couples UTS/Strates issus du Datamart. Il se présentera sous la forme d’un fichier excel à 4 colonnes avec autant de lignes que de couples UTS/Strates (cf. exemple ci-dessous ).



|    ID UTS    |    N° strate    |    ID UTT    |    Couche    |
|--------------|-----------------|--------------|--------------|
|    101       |    1            |    1         |    1         |
|    102       |    1            |    1         |    1         |
|    101       |    2            |    1         |    2         |
|    101       |    3            |    1         |    2         |
|    101       |    4            |    1         |    2         |
|    102       |    2            |    1         |    2         |
|    104       |    1            |    2         |    1         |
|    104       |    2            |    2         |    2         |
|    104       |    3            |    2         |    2         |
|    …         |    …            |    …         |    …         |



# 2. Etapes de traitement :

## 2.2- Import de l’environnement de travail et des données

On charge l’environnement de travail (à remplir par l’utilisateur) pour donner le chemin d’accès aux données (type D:/Donnees/…) et le nom de deux fichiers csv contenant les données d’entrées :
	t_var = le datamart relatif à l’étude
	t_utt = le fichier de jointure (couples UTS/Strates avec l’horizon du sol TypTerres )

## 2.2- « Nettoyage » des données : cas des horizons O/AH

Dans t_var, suppression des lignes correspondant à des strates de type O du datamart.
Commentaires : AH (spécifique au fichier de Joël : si deux strates commencent à 0 on prend la deuxième) 
Concaténation des variables issues de plusieurs méthodes différentes pour obtenir une seule donnée modale pour chaque variable. On s’intéresse uniquement aux valeurs modales et aux modes PRIN.  

## 2.3- Jointure afin d’obtenir un tableau horizontalisé des variables. A chaque ligne du tableau correspond un couple UTS/Strate

On joint les tables t_var et t_utt. La jointure se fait sur les champs ID_UTS et NO_STRATE. Il s’agira d’une jointure de type RIGHT JOIN (on conserve tous les champs contenus dans la table t_utt).

## 2.4- Calcul des surfaces de chaque UTS et de chaque UTT

Afin de calculer les modales (moyennes pondérées à la surface par UTT), on calcule la surface des UTS et la surface totale des UTT  pour chaque étude.
Pour chaque UTS : 
$surf_uts = pourcent * surf_unit$
(champs des tables l_ucs_uts et ucs).

Même si l’UTS est présente plusieurs fois dans l’ucs, le pourcentage englobe la totalité des répétitions.
La surface de l’UTT correspond donc à la somme des surfaces des UTS qui la compose, on aura donc pour chaque UTT :

$ SurfUTT = \sum_{n=1}^{n}surfUTS_n $

On définit donc un pourcentage de l’UTS par UTT : Surf_uts / Surf_utt   Ce pourcentage sera repris pour le calcul des valeurs. 
Exemple :

| Champs fournis |  |        |          |        | Champs calculés         |          |          |
|----------------|-----------------|--------|----------|--------|----------|----------|----------|
| ID_UCS         | Surface_UCS     | ID_UTS | pourcent | ID_UTT | Surf_UTT | Surf_UTS | %uts_utt |
| 1              | 500             | 101    | 50       | 1      | 750      | 250      | 33.3     |
| 1              | 500             | 102    | 30       | 1      | 750      | 150      | 20       |
| 1              | 500             | 103    | 20       | 1      | 750      | 100      | 13.3     |
| 2              | 250             | 205    | 40       | 1      | 750      | 100      | 13.3     |
| 2              | 250             | 210    | 45       | 1      | 750      | 112.5    | 15       |
| 2              | 250             | 100    | 15       | 1      | 750      | 37.5     | 5        |


## 2.5- Calcul des statistiques sur les variables quantitatives pour chaque couple UTT/Horizon

Dans le script, on définit les champs correspondants aux variables quantitatives des strates. On prendra toujours le champ « moyenne» ou « modale  » de Donesol.

### Boucle 1 : 
Pour les variables i définies de 1 à m :

### Boucle 2 : 
Pour chaque couple UTT/Horizon j  de 1 à n :

1. On fait la moyenne pondérée (MP) par la surface des UTS qui composent l’UTT de la variable i mesurée dans la strate de chaque UTS correspondantes.

$ MP(Var_i  de l'UTT_j) =  \frac{\sum{}^{ij}surfUTS_j \times var_ij }{\sum{}^{j}surfUTS_j}$

2. On calcule le min et le max pour le couple UTT/Horizon : on prend le minimum et le maximum des valeurs modales (Donesol) prise par chaque couple UTS/strate

**Exemple 1 : ** cas d’une couche composée d’une unique strate par UTS 

| UTS                 | strate | UTT    | H   | argile   | Pourcent |          |    |
|---------------------|--------|--------|-----|----------|----------|----------|----|
| Surf_uts / Surf_utt |        |        |     |          |          |          |    |
| 101                 | 1      | 1      | 1   | 26       | 10       |          |    |
| 102                 | 1      | 1      | 1   | 28       | 25       |          |    |
| 208                 | 1      | 1      | 1   | 35       | 45       |          |    |
|                     |        |        |     |          |          |          |    |
|                     |        |        |     |          |          |          |    |
| UTT                 | couche | strate | UTS | Surf_UTT | Surf_UTS | Pourcent |    |
| Surf_uts / Surf_utt | argile |        |     |          |          |          |    |
| 1                   | 1      | 1      | 101 | 500      | 50       | 10       | 26 |
| 1                   | 1      | 1      | 102 | 500      | 125      | 25       | 28 |
| 1                   | 1      | 1      | 208 | 500      | 325      | 65       | 35 |

_Résultat : _valeur moyenne : 32.35 (26x50+28x125+35x325)/500
Valeur minimale 26 
Valeur max : 35 
Le tableau final :
| UTT | H | Taux argile modal | Taux argile min | Taux argile max |
|-----|---|-------------------|-----------------|-----------------|
| 1   | 1 | 32.35             | 10              | 35              |
 
**Exemple 2 :   **cas d’une couche composée par plusieurs strates d’une même UTS

| UTT | couche | UTS | strate | Surf_UTT | Surf_UTS | Mod_Var |
|-----|--------|-----|--------|----------|----------|---------|
| 4   | 2      | 45  | 2      | 400      | 250      | 25      |
| 4   | 2      | 45  | 3      | 400      | 250      | 12      |
| 4   | 2      | 33  | 2      | 400      | 150      | 20      |

Valeur modale = 
$18.85 = \frac{(25x250+12x250+20x150)}{(250+250+150)}$
Valeur min = 12
Valeur max =25

On stocke le résultat dans un tableau nommé « stats_UTT_horiz ». Ce tableau contient x lignes et 3y colonnes (x = nombre de couples UTT/horizon distincts et y = nombre de variables quantitatives (3 car modale/min/max)).

Cas particulier des épaisseurs : 
On prend les champs prof_appar_min, prof_appar_moy, prof_appar_max.
