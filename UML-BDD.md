```mermaid
erDiagram

    User ||--|| STATS : contains
     STATS ||--}o COURSES : contains 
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
      dateFormat date
    }

```
 