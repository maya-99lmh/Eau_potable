<a href="https://powerbi.microsoft.com/" target="_blank">
  <img src="https://img.shields.io/badge/Power_BI-F2C811?style=for-the-badge&logo=powerbi&logoColor=black" alt="Power BI"/>
</a>

# Eau_potable
Faites une étude sur l'eau potable_PowerBI
# Project 10 - OpenClassRoom - Etude Eau Portable

Vous êtes consultant data analyst en mission dans l’ONG DWFA (Drinking Water For All) ; elle a pour ambition de donner accès à l’eau potable à tout le monde.

Logo DWFA

DWFA présente 3 domaines d’expertise :

Création de services d’accès à l’eau potable
Modernisation de services d’accès à l’eau déjà existants
Consulting auprès d’administrations/gouvernements à propos des politiques d’accès à l’eau
L’association a effectué une demande de financement auprès d’un bailleur de fonds en présentant ces 3 domaines d’expertise.

Ces nouveaux financements, s’ils sont accordés par le bailleur, pourront permettre d’investir dans un des domaines d’expertise dans un pays encore indéterminé.

Voici le mail que le chef de mission vous a envoyé :

```sh
Objet : Briefing étude eau potable

De : Thibaut Renard

À : Moi

Bonjour,

Comme discuté pendant la réunion de lancement, voici un rappel de tes objectifs.
Nous avons besoin d’un tableau de bord pour : 
identifier les pays qui rencontrent des difficultés d’accès à l’eau potable ;
identifier ceux pour lesquels concentrer nos efforts. 

Pour ça, il faudra représenter des indicateurs relatifs à nos 3 domaines d'expertise.
Sélectionne les indicateurs qui te semblent pertinents (cf le compte rendu de la réunion en pièce jointe).

Nous aurons besoin de 3 vues (cf compte rendu de réunion).
Tes prédécesseurs ont utilisé Tableau. Tu peux donc travailler avec cet outil en créant une histoire Tableau que tu partageras sur Tableau Public, mais tu peux également utiliser PowerBI.

J’aimerais d’abord que tu synthétises nos demandes via un document en présentant les indicateurs que tu as choisi de visualiser pour chaque vue. Si tu le souhaites, tu peux réaliser une version basse fidélité du résultat final comme un “blueprint” ou un “mockup”. Je t’ajoute des exemples en pièces jointes. 

N’oublie pas d’optimiser ton tableau de bord pour qu’il soit le plus accessible possible. Je serais très intéressé par une démonstration de son fonctionnement.

PS : Concernant le dataset, nous avons fait appel à un data engineer qui a récolté les données dont tu as besoin pour l’analyse (ci-jointes). 
Tu trouveras aussi un dictionnaire des données dans le zip, mais regarde les sites de l’OMS et de la FAO si tu veux plus de détails. 
Tu peux même récupérer d’autres données si cela te semble intéressant mais les données en pièce jointe sont suffisantes pour faire une première analyse.
Je te remercie et te souhaite une belle journée.

Thibaut Renard

Chef de mission

Pièces jointes : 

CR réunion de lancement
Exemple : Blueprint
Exemple : mockup
donnees_eau_potable.zip
```

## Notes



Le fonctionnement de la fonctionTODAY().

Le fonctionnement de la fonctionDATESBETWEEN() pour filtrer une colonne de dates.

Utilisez les fonctions de base telles queTODAY,NOW,DAY,MONTH, etYEARpour extraire et manipuler des objets de date.

Vous pouvez ajouter des tables de dates à votre modèle de données avec la fonctionCALENDAR lorsque vous avez besoin de filtrer votre modèle de données sur une plage de dates cohérente entre toutes les tables.

Les fonctions Time Intelligence vous permettent de comparer des périodes temporelles dans vos données. 


Correction P1C6
 ● Dans DAX Studio (ou DAX Queries) on utilise EVALUATE pour réaliser une requête. Ensuite grâce à la fonction SUMMARIZE on calcule la table de synthèse par secteur 
d’activité. Avec la fonction CALCULATE on calcule dans une colonne dédiée la popularité des annonces en divisant le nombre de vues des annonces par la durée de présence 
de ces annonces en ligne. On agrège le résultat par secteur d’activité avec AVERAGEX pour obtenir une moyenne. Enfin on utilise ici ORDER BY pour classer les résultats 
dans l’ordre descendant.

```SQL

EVALUATE
SUMMARIZE (
  industries,
industries[industry_id],
industries[industry_name],
"Postings Popularity",
CALCULATE (
AVERAGEX (
          postings,
DIVIDE ( postings[views], postings[hiring_duration] ))))
ORDER BY [Postings Popularity] DESC

 ```
