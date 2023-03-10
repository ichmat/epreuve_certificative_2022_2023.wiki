```mermaid
erDiagram
    User ||--|| TOWN : Have
    User ||--|| STATS : Have
     STATS ||--}o COURSES : Use 
     TOWN ||--}o RESSOUCES : Contains 
     TOWN ||--}o BUILDING : contains 
     TOWN ||--}o ATTACK : contains 
     BUILDING ||--|| POSITION : Need
     BUILDING ||--|| CRAFTRESSOURCES : Need
     %% }o zero or more / only one ||

    User {
      int  userId PK
      string mail
      string pseudo
      string password
      int poid 
      int taille
      int VMA
    }

    STATS {
      int statsId PK 
      int idCourse FK
      int vitesseMoyenne
    }

    
    COURSES {
      int courseId PK 
      int vitesse
      int distance
      int temps
      string difficultLevel
      dateFormat date
    }
        TOWN {
      int townId
      int userId FK
      int ressourcesId FK
      int buildingId FK
    }
        ATTACK {
      int attackId
      int townId FK
      int level 
    }
        RESSOUCES {
      int ressourcesId PK
      string name
      int count
    }
        BUILDING {
      int buildingId PK
      string name
    }
        CRAFTRESSOURCES {
      int craftRessourcesId PK
      int buildingId FK
      int ressourcesId FK
      int count
    }
        POSITION {
      int buildingId FK
      int x
      int z
      int y
    }
```
 