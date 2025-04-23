# SDHSS core
## Compatibilité avec le CIDOC CRM 7
L'ensemble des classes, propriétés et relations du CIDOC CRM 6.2 utilisées dans SDHSS existent dans le CIDOC CRM 7.1.x., aucune modification n'est requise.
## Compatibilité avec les autres espaces de référence
### SDHSS Intellectual and Literary Life
Aucune relation n'existe depuis SDHSS vers SDHSS int, l'espace de noms peut donc être supprimé sans crainte de la liste des espaces de référence de SDHSS.
### FRBRoo
Une seule relation existe depuis SDHSS vers FRBRoo
- frbroo:F28 Expression Creation [rdfs:subclassOf](http://ontome.net/class/244/namespace/6#class-hierarchy) sdh:C46 Intentional Expression

Comme nous considérons que le FRBRoo n'est plus dans le domaine SDHSS, je propose de supprimer cette relation hiérarchique, cela permettrait de supprimer le FRBRoo (qui n'est pas compatible CIDOC CRM 7.1.x) des espaces de référence de SDHSS.

### SDHSS CIDOC CRM supplement

[SDHSS CIDOC CRM supplement](https://ontome.net/namespace/109)

Trois relations existent depuis SDHSS vers CRM sup
- sdh:C41 Relative Location of a Physical Thing [sdh:P16 at distance](https://ontome.net/ns/sdhss/P16) crm-sup:C13 Length
- sdh:C52 Physical Set [sdh:P66 was or is composed of object of type](https://ontome.net/ns/sdhss/P66) crm-sup:C4 Physical Human-Made Thing Type
- sdh:C55 Physical Human-Made Thing Classification [sdh:P73 classifies with](https://ontome.net/ns/sdhss/P73) crm-sup:C4 Physical Human-Made Thing Type


[proposition VA] Comme SDHSS est l'ontologie core du domaine SDHSS, je propose de transférer ces propriétés dans SDHSS CRM supplement, ce qui nous permettrait de supprimer ce dernier des espaces de référence de SDHSS.

Ces modifications permettraient de ne conserver que le CIDOC CRM des espaces de référence de SDHSS et de gagner en cohérence dans la hiérarchie ontologique : CIDOC CRM > SDHSS > extensions SDHSS.

[FB, 23 avril 2025] Il s'agit dans ce cas à proprement parler d'une extension du CIDOC CRM, dans le contexte certes de l'écosystème SHDSS. Du coup, ça ne pose pas de problème cette dépendance: supplement étend CRMbase et SDHSS core se réfère aux deux.





# SDHSS Social, legal and economic life

## Compatibilité avec le CIDOC CRM 7
L'ensemble des classes, propriétés et relations du CIDOC CRM 6.2 utilisées dans SDHSS social existent dans le CIDOC CRM 7.1.x., aucune modification n'est requise.
## Compatibilité avec les autres espaces de référence
### FRBRoo
Aucune relation n'existe entre FRBRoo et SDHSS soc, FRBRoo peut être supprimé sans crainte de la liste des espaces de référence de SDHSS social.
### SDHSS CIDOC CRM supplement
Une seule relation existe depuis SDHSS social vers SDHSS CIDOC CRM supplement
- sdh-so:P64 has type of participation [rdfs:subpropertyOf](http://ontome.net/property/2274/namespace/112#property-hierarchy) crm-sup:P2 has item type

Il s'agit d'une erreur, sdh-so:P64 est sous-propriété de crm:P2. Après correction, SDHSS CIDOC CRM supplement peut donc être supprimé sans crainte des espaces de référence de SDHSS social.

### SDHSS Education, Higher Education and Academies
Aucune relation n'existe depuis SDHSS soc vers SDHSS Education. SDHSS Education peut être supprimé sans crainte de la liste des espaces de référence de SDHSS social.

# SDHSS CIDOC CRM supplement

[SDHSS CIDOC CRM supplement](https://ontome.net/namespace/109)

## Compatibilité avec le CIDOC CRM 7
L'ensemble des classes, propriétés et relations du CIDOC CRM 6.2 utilisées dans SDHSS CIDOC CRM supplement existent dans le CIDOC CRM 7.1.x., aucune modification n'est requise.
## Compatibilité avec les autres espaces de référence
### CRMdig
Une seule relation existe depuis SDHSS CIDOC CRM supplement vers CRMdig :
- crmdig:D1 Digital Object [crm-sup:P3 has digital object type](https://ontome.net/ns/sdh-crm-supplement/P3) crm-sup:C7 Digital Object Type

crmdig:D1 existant dans CRMdig 4.0 qui est compatible avec le CIDOC CRM 7.1.3, il suffit de mettre à jour la version de CRMdig.

### CRMsci
Une seule relation existe depuis SDHSS CIDOC CRM supplement vers CRMsci :
- crmsci:S4 Observation [crm-sup:P30 observed entity type](https://ontome.net/ns/sdh-crm-supplement/P30) crm-sup:C32 Observed Entity Type

crmsci:S4 existant dans CRMsci 2.0 qui est compatible avec le CIDOC CRM 7.1.3, il suffit de mettre à jour la version de CRMsci.
### FRBRoo
Six relations existent depuis FRBRoo vers SDHSS CIDOC CRM supplement et appartenant à l'espace de noms crm-sup :
- frbroo:F5 Item [crm-sup:P2 has item type](https://ontome.net/ns/sdh-crm-supplement/P2) crm-sup:C5 Item Type
- frbroo:F31 Performance [crm-sup:P27 has performance type](https://ontome.net/ns/sdh-crm-supplement/P27) crm-sup:C29 Performance Type
- frbroo:F18 Serial Work [crm-sup:P31 has serial work type](https://ontome.net/ns/sdh-crm-supplement/P31) crm-sup:C33 Serial Work Type
- frbroo:F2 Expression [crm-sup:P4 has expression type](https://ontome.net/ns/sdh-crm-supplement/P4) crm-sup:C6 Expression Type
- frbroo:F3 Manifestation Product Type [crm-sup:P5 has type of manifestation product type](https://ontome.net/ns/sdh-crm-supplement/P5) crm-sup:Type of manifestation product type
- frbroo:F4 Manifestation Singleton [crm-sup:P6 has manifestation singleton type](https://ontome.net/ns/sdh-crm-supplement/P6) crm-sup:C10 Manifestation Singleton Type

Comme nous considérons que FRBRoo n'est plus dans le domaine SDHSS, je propose de supprimer ces propriétés, cela permettrait de supprimer le FRBRoo (qui n'est pas compatible CIDOC CRM 7.1.x) des espaces de référence de SDHSS CIDOC CRM supplement. Cela ne devrait pas poser de problème dans la Toolbox, les données créées avec des classes/propriétés obsolètes sont conservées. À terme, des équivalences seront proposées directement dans SDHSS.

# SDHSS Education, Higher Education and Academies 

## Compatibilité avec le CIDOC CRM 7
L'ensemble des classes, propriétés et relations du CIDOC CRM 6.2 utilisées dans SDHSS CIDOC CRM supplement existent dans le CIDOC CRM 7.1.x., aucune modification n'est requise.

## Compatibilité avec les autres espaces de référence

### SDHSS CIDOC CRM supplement
Aucune relation n'existe entre SDHSS sup et SDHSS Education. SDHSS sup peut être supprimé sans crainte de la liste des espaces de référence de SDHSS social.

### SDHSS Social, legal and economic life ongoing
Quatre relations existent depuis SDHSS Education vers SDHSS Social.