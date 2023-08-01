# BDD

## UML

![image](https://github.com/ichmat/epreuve_certificative_2022_2023/assets/54627723/5a381e23-0d53-4f11-ad5d-2d2a9fffd7e9)

## MLD

![image](https://github.com/ichmat/epreuve_certificative_2022_2023/assets/54627723/f76c53b3-c76e-4d9c-92b2-0e01c72ad19c)

## Mermaid UML (pas à jour)

```mermaid
erDiagram
    User ||--|| TOWN : Have
    User ||--|| STATS : Have
    User ||--o{ COURSES : Contains 
    TOWN ||--o{ RESSOURCESCONTAIN : Contains 
    TOWN ||--o{ BUILDING : Contains 
    TOWN ||--o{ ATTACK : Contains 
    BUILDING ||--o| POSITION : Have
    CRAFTRESSOURCES }o--|| BUILDINGINFO : Contains
    CRAFTRESSOURCES }o--|| RESSOURCES : Contains
    CRAFTITEM }o--|| BUILDINGINFO : Contains
    CRAFTITEM }o--|| ITEM : Contains
    UPGRADERESSOURCES }o--|| BUILDINGINFO : Contains
    UPGRADERESSOURCES }o--|| RESSOURCES : Contains
    UPGRADEITEM }o--|| BUILDINGINFO : Contains
    UPGRADEITEM }o--|| ITEM : Contains
    REPAIRRESSOURCES }o--|| BUILDINGINFO : Contains
    REPAIRRESSOURCES }o--|| RESSOURCES : Contains
    BUILDING |o--o| BUILDINGDEF : Composition
    BUILDING |o--o| BUILDINGPRODUCTION : Composition
    BUILDING |o--o| BUILDINGOTHER : Composition
    BUILDING }o--|| BUILDINGINFO : Use
    BUILDINGPRODUCTION ||--|| RESSOURCES : Contains

    User {
        int  userId PK
        string mail
        string pseudo
        string password
        double poidKg
        int tailleCm
        double VMAKmH
    }

    STATS {
        int statsId PK 
        int userId FK
        int vitesseMoyenne
        int totalCalorieDepense
        dateFormat lastCourse
    }
    
    COURSES {
        int courseId PK 
        int userId FK 
        int speed
        int distance
        long timeSec
        int difficultLevel
        dateFormat date
    }

    TOWN {
        int townId PK
        int userId PK, FK
    }
    
    ATTACK {
        int attackId PK, FK 
        int townId PK, FK 
        dateFormat appearanceDate
        int power
    }

    BUILDING {
        int buildingId PK
        int townId FK
        int buildingInfoId FK
        int life
        int level
    }

    BUILDINGINFO {
        int buildingInfoId PK
        string name
        int maxLife
        int maxLevel
        int type
    }

    BUILDINGOTHER{

    }

    BUILDINGDEF{
        int power
        int multPerLevel
    }

    BUILDINGPRODUCTION{
        int ressourcesId FK
        int production
        int multPerLevel
    }
    
    CRAFTRESSOURCES {
        int buildingId PK, FK
        int ressourcesId PK, FK
        int count
    }

    CRAFTITEM {
        int buildingId PK,FK
        int itemId PK,FK
        int count
    }

    UPGRADEITEM {
        int buildingId PK, FK
        int itemId PK, FK
        int count
    }

    UPGRADERESSOURCES {
        int buildingId PK, FK
        int ressourcesId PK, FK
        int count
    }

    REPAIRRESSOURCES {
        int buildingId PK, FK
        int ressourcesId PK, FK
        int count
        double levelMutliplicator
        long timeSec
    }

    ITEM {
        int itemId PK
        string itemName
        int itemRarity
    }

    RESSOURCESCONTAIN{
        int ressourcesId PK, FK
        int townId PK, FK
        int count
    }
    
    RESSOURCES {
        int ressourcesId PK
        string name
    }

    POSITION {
        int buildingId FK
        int x
        int y
        int z
    }
```
 