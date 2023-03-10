```mermaid
erDiagram
    User ||--|| TOWN : got
    User ||--|| STATS : contains
     STATS ||--}o COURSES : contains 
     TOWN ||--}o RESSOUCES : contains 
     TOWN ||--}o BUILDING : contains 
     BUILDING ||--|| POSITION : contains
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
      int townId PK 
      int ressourcesId FK
      int buildingId FK
    }
        RESSOUCES {
      int ressourcesId PK
      string name
      int count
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
        POSITION {
      int buildingId FK
      int x
      int z
      int y
    }

```
 