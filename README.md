# Coopliothek

```mermaid
classDiagram
    class Library {
        -members : List~Member~
        -articles : List~Article~
        +addMember(member : Member) int
        +removeMember(id : int) void
        +getMember(id : int) void
        +getAllMember() List~Member~
        +addArticle(article : Article) int
        +removeArticle(id : int) void
        +getArticle(id : int) void
        +getAllArticle() List~Article~
        +rentArticle(article : Article, member : Member) void
        +returnArticle(article : Article) void
    }

    class Member {
        +ID : int
        -firstName : String
        -lastName : String
        -email : String
        -rentedArticles : List~Article~
        +getFirstName() String
        +getLastName() String
        +getEmail() String
        +getRentedArticles() List~Article~
    }

    class Rentable {
        <<interface>>
        +isRented() boolean
        +getRenter() Member
        +setRenter(renter : Member) void
        +removeRenter() void
    }

    class Creatable {
        <<interface>>
        +createPerDialogue() Article
    }

    class Article {
        <<abstract>>
        +ID : int
        -name : String
        -rentedTo : Optional~Member~
        +getName() String
        +getRenter() Member
    }

    class Book {
        -author : String
        -genre : Genre
        +getAuthor() String
        +getGenre() Genre
    }

    class Dvd {
        -genre : Genre
        -duration : int
        +getGenre() Genre
        +getDuration() int
    }

    class Cd {
        -mainArtist : String
        -songs : List~Song~
        +getDuration() int
        +getSongs() List~Song~
    }

    class Song {
        -name : String
        -artist : String
        -duration : int
        +getName() String
        +getArtist() String
        +getDuration() int
    }

    class Genre {
        <<enum>>
        FICTION
        HORROR
        THRILLER
        FANTASY
    }

    Article <|-- Book
    Article <|-- Cd
    Article <|-- Dvd
    Library "1"--"*" Article
    Library "1"--"*" Member
    Rentable <|.. Article
    Creatable <|.. Article
    Book --"1" Genre
    Dvd --"1" Genre
    Cd "1"--"1..n" Song
```
