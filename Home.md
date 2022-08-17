# BADAAS (Backend And Distribution as a service)

Cette documention a pour but d'expliquer comment fonctionne la partie stockage d'objets de BADAAS. 

## Définition de la problématique principale

Nous construisons un BaaS, nous voulons que nos utilisateurs puisse créer des objets, y accéder, les modifier, les trier selon leurs critères et enfin les supprimer. Badaas devra offrir une interface de query performante et permettant d'exprimer des conditions d'une manière similaire à ce que le language de query SQL propose. 

Contrairement à d'autre BaaS, BADAAS ne stocke pas n'importe quel objet que les utilisateurs lui soumette. En effet, BADAAS va stocker les objets de manière structurée, l'utilisateur va définir un schéma qui va définir la structure des données qu'il souhaite stocker dans BADAAS. Cette structure va permettre de vérifier que les objets sont de la bonne forme et qu'il ne contienne pas de données indésirables ou de données ne correspondant pas au schéma. L'utilisateur n'a donc pas à s'assurer de lui même de l'intégrité des données. Afin de ne pas créer de confusion à la lecture de ce document, nous allons appeller ce schéma créé par l'utilisateur: **le Schéma Utilisateur (SU)**.

## Partie Technique
### EAV

Nous devons donc stocker des données de manière structurée. Il y a deux approches possible ici: 
-  Créer les tables SQL en base dynamiquement et construire des requêtes SQL pour récupérer les objets.
-  Utiliser un design pattern fait pour gérer ce genre de cas: à savoir ici un pattern [EAV](https://en.wikipedia.org/wiki/Entity%E2%80%93attribute%E2%80%93value_model) modifié.

Nous avons choisi la seconde option pour l'instant.


### Stockage du Schéma utilisateur

Nous allons stocker le *schéma utilisateur* dans la BDD. Voici la forme que cela va va prendre en base.

```mermaid
classDiagram
    class EntityType{
        ID : uint 
        CreatedAt : time.Time
        UpdatedAt : time.Time
        Name : string
    }

    EntityType --> "* Attributs" Attribut
    class Attribut{
        ID : uint 
        CreatedAt : time.Time
        UpdatedAt : time.Time
        Name : string
        Unique : bool
        Required : bool

        
        Default : bool 
        DefaultInt : int
        DefaultBool : bool
        DefaultString : string
        DefaultFloat : float64

        // the type the values of this attr are. Can be "int", "float", "string", "bool", "relation"
        
        TargetEntityTypeId uint // name of the EntityType
    }

    Attribut --> "1 ValueType" ValueType_t


    class ValueType_t{
    <<enumeration>>
    RelationValueType  = "relation"
	BooleanValueType   = "bool"
	StringValueType    = "string"
	IntValueType       = "int"
	FloatValueType     = "float"
}
```

- `EntityType`: cette table décrit un type d'objet (exemple: un EntityType avec le nom "Bird" décrit un type oiseau)
  - `Name`: le nom de l'EntityType
- `Attribut`: cette table décrit les attributs associés au type d'objets. Ils sont caractérisé par leur unicité, leur valeur par defaut, le fait qu'il soit "required", ou bien le type de donnée qu'il représente.  (exemple: quand on décrit un oiseau, on voudrait pouvoir y associer une taille (un int), et un nom d'espèce (une string)).
  - `Name`: le nom de l'Attribut
  - `Unique`: 
  - `Required` : force l'utilisateur, lors de la création de l'objet, à donner une valeur à cet attribut
  - `Default`: Indique si une valeur par defaut existe pour cet attribut.
  - `Default<T>`: Valeur par default pour le type de donnée que l'Attribut représente. 
    

Par exemple:  on souhaite modéliser un type oiseau qui va avoir un attribut qui représente le nom de l'espèce avec une valeur par défault `"mésange"` et un autre attribut qui représente sa taille (un int, requis, sans valeur par defaut). On entrer les données suivantes en BDD.

****Attribut:****
|ID|CreatedAt|UpdatedAt|Name|Unique|Required|Default|DefaultInt|DefaultBool|DefaultString|DefaultFloat|ValueType| entity_type_id |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|1|`"ven. 12 août 2022 15:01:07 CEST"`|`"ven. 12 août 2022 16:01:08 CEST"`|`specie`|false|false|true|0|false|`"mésange"`|0.0|StringValueType|1|

****EntityType:****
|ID|CreatedAt|UpdatedAt|Name|
|:---:|:---:|:---:|:---:|
|1|`"ven. 12 août 2022 15:01:07 CEST"`|`"ven. 12 août 2022 16:01:08 CEST"`|`"bird"`|

### Stockage des objets

Maintenant que les objets ont une structure définie en BDD. Il est temps de se pencher sur la manière de stocker les objets correspondant aux types. Voici la forme que cela va prendre en BDD. 

```mermaid
classDiagram
    class EntityType{
        (...)
    }

    EntityType --> "* Attributs" Attribut
    class Attribut{
        (...)
    }

    Attribut --> "1 ValueType" ValueType_t

    class Entity {
        ID : uint 
        CreatedAt : time.Time
        UpdatedAt : time.Time
    }
    class Value {
        ID : uint 
        CreatedAt : time.Time
        UpdatedAt : time.Time
        IsNull      bool
        StringVal   string
        FloatVal    float64
        IntVal      int
        BoolVal     bool
        RelationVal uint // pointer to another entity
    }

    Value --> "1 Attribut" Attribut
    Value "* Value" --> "1 Entity" Entity
    Entity --> "1 EntityType" EntityType




    class ValueType_t{
    <<enumeration>>
    (...)
}
```

On va reprendre notre exemple avec le type "oiseau". Si on veut stocker objet de type oiseau qui est un rouge-gorge avec une taille de 5 cm alors on va rendre les données suivante dans la db.

**Entity:**
|ID|CreatedAt|UpdatedAt|entity_type_id|
|:---:|:---:|:---:|:---:|
|1|`"ven. 12 août 2022 15:01:07 CEST"`|`"ven. 12 août 2022 16:01:08 CEST"`|1|

****Value:****
|ID|CreatedAt|UpdatedAt|IsNull|StringVal|FloatVal|IntVal|BoolVal|RelationVal| attribut_id |
|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|:---:|
|1|`"ven. 12 août 2022 15:01:07 CEST"`|`"ven. 12 août 2022 16:01:08 CEST"`|false|`""`|0.0|0|false|0|1|


### API REST

Pour créer, requêter de manière simple, modifier et supprimer des objets, nous allons créer une API REST.
Nous suivons actuellement les recommendation de Roy Fielding, l'inventeur de REST sur le site [www.restapitutorial.com](https://www.restapitutorial.com).

### Metadata
L'API REST et l'endpoint de query (voir suite) vont devoir renvoyer des informations complémentaires quand une requête renvoie plusieurs éléments. (ici ces informations sont nommées métadata.)

*Par exemple:*

Requête
```
# GET ALL BIRDS
GET {{URI}}/objects/bird/ HTTP/1.1
content-type: application/json
```
Réponse
```
HTTP/1.1 200 OK
Date: Tue, 16 Aug 2022 07:49:05 GMT
Content-Type: text/plain; charset=utf-8
Connection: close
Transfer-Encoding: chunked

[
  "metadata": {
    "number": 5
    ...
  },
  "data": {
    {
      "id": 3,
      "type": "bird",
      "attrs": {
        "color": "blue",
        "specie": "mésange",
        "height": 8,
        "owner": 1
      }
    },
    {
      "id": 4,
      "type": "bird",
      "attrs": {
        "color": "red",
        "specie": "aigle",
        "height": 10,
        "weight": 5.2,
        "owner": 1
      }
    },
    {
      "id": 5,
      "type": "bird",
      "attrs": {
        "color": "orange",
        "specie": "mésange",
        "height": 6,
        "weight": 10.2,
        "owner": 1
      }
    },
    ...
  }
]
```


### Requêtes avancées 

Nous allons définir un endpoint spécifique pour les requêtes avancées (`/query` par exemple)

Par exemple:

Imaginons que l'on veut modéliser des oiseaux (même type que que ci-dessus avec quelques attributs en plus) et des humains qui sont les possesseurs des oiseaux. 

on a :

```
Human:
    name: string

Bird:
    specie: string
    color: string
    height: int
    weight: float
    owner: Human
```
On veut faire des requêtes complexes sur ce schéma utilisateur. Comme `récupérer toutes les couleurs des oiseaux qui ont un propriétaire ayant le nom "bob"`
En << simili SQL >> cela donnerait alors `SELECT bird.color FROM bird, human WHERE bird.owner == human.id and human.name == "bob";`

Finalement cette requête complexe serait exprimée en JSON par 
```JSON
{
  "attrs": ["bird.color"],
  "tables": ["bird", "human"],
  "condition": {
    "operator": "&&",
    "conditions": [
      {
        "operator": "",
        "comparaison": {
          "operator": "==",
          "expre1": {
              "type": "ref",
              "value": "bird.owner"
          } ,
          "expre2": {
              "type": "ref",
              "value": "human.id"
          }
        }
      },
      {
        "operator": "",
        "comparaison": {
          "operator": "==",
          "expre1": {
              "type": "ref",
              "value": "human.name"
          } ,
          "expre2": {
              "type": "value",
              "value": "bob"
          }
        }
      }
    ]
    }
}
```

Il va falloir également pouvoir ajouter des critères qui ne sont pas des attributs a proprement parler. La date de création, de modification ou même l'id d'une entité ne sont pas des attributs mais il faudra pouvoir les comparer à des valeurs pour contruire des requêtes usuelles. Par exemple: `récupérer toutes les couleurs des oiseaux qui on été créé avant telle date;`


#### Requêtes avancées execution flow

```mermaid
flowchart TB
    subgraph "error handling"
    Z["return the error as an http error and a json struct '{'error': ~error_msg~}'"]
    end

    id1((input json)) --> B

    subgraph "main execution flow"
    B[Parse json to go struct]-->C{Valid ?}
    C -- No --> Z
    C -- Yes --> D[extract first level\n Ref vs value evaluation]
    D --> F{Is there some\n evaluations\n that can be used \nin the SQL query}
    F -- No --> E[Get all entities from the `query.tables` array]
    E --> I
    F -- Yes --> G[Build SQL query]
    G --> H[Run sql qury and parse output]
    H --> I[create an Iteration Manager with the returned objects]
    I --> J[Get Selected record]

    subgraph "Iteration through cardinal products"
        direction LR
        J-->L[Build cardinal tables]
        L --> M[Run evaluation tree]
        M --> MM{Are conditions\n validated ? }
        MM -- Yes --> N[Add Selected record to ReturnRecordSet]
        MM -- No --> O{"IterationManager.Next()"}
        N --> O    
        O -- Yes --> J
    end
    O -- No --> P["Run post processing on ReturnRecordSet (sorting filter, unique filter)"]
    end
    P --> R[Parse record to json]
```

La requête est exprimée en json, le schéma qu'elle doit suivre correspond à la structure "Query" implementée en golang. Cette structure imite celle d'une requête SQL, permettant ainsi l'évalutation d'un arbre de conditions. 

La requête est parsée dans une structure nommée "Query" qui la représente. Cette structure est analysée pour extraire les conditions du premier niveau. Les conditions de premier niveau sont les conditions sur une seule table, celle qui porte sur plusieurs tables sont de second niveau.

> Dans `SELECT bid.specie FROM human, bird WHERE bird.id == 1 and bird.color == blue or ('human.id == bbird.owner);` la condition de premier niveau est `bird.id == 1 and bird.color == blue`, la partie après le *ou* est de second niveau car on doit requêter les tables `human` et `bird`.

Si on ne peut pas en extraire, alors on récupère tout les objets des tables demandées (ici human et bird), sinon, on créé une query sql pour récupérer le moins possible d'objets afin de raccourcir au maximum le temps de traitement. Cette query est lancée et le résultat est parsé. 

On créé ensuite un IterationManager avec les objets chargés en mémoire. L'IterationManager est un objet générique capable de sélectionner des objets dans plusieurs liste pour créer par la suite un produit cartésien local, évitant ainsi l'explosion de l'empreinte mémoire lors du calcul de ce produit sur l'entiereté des tables. 

Avec les objets sélectionnés, on va ensuite construire le produit cartésien local, et évaluer l'arbre de condition. S'il est validé, on va ensuite garder les champs de retour dans le set des valeur de retour, si non, on passe à la prochaine sélection. 

Quand il n'y a pas de nouvelle sélection à traiter, on applique les filtres comme l'unicité ou celui tri dans sur un champ particulier et on parse le set de retour ainsi obtenu en json et on le renvoie.