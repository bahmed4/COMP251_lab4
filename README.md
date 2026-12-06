# Lab 4 - From Relational Schema to Document Databases
This lab will meet the following objectives:

1.  Distinguish the difference between a relational and non-relational database schema.

2.  Interpret JavaScript object notation(JSON) data exchange format

## Instructions
For this lab, you'll explore the process of converting a relational database schema into a non-relational document schema suitable for MongoDB. You'll work with the given Album and Artist tables and learn to represent the data in JSON format.

![alt text](https://instructorc.github.io/site/slides/database/images/general/album_artist_erd.PNG)

You will use the README.md file to document your JSON code using the data listed below.
```
artistID,artistName
1,'Marvin Gaye'
2,'The Beach Boys'
3,'Joni Mitchell'
4,'Stevie Wonder'
5,'The Beatles'
6,'Nirvana'
7,'Fleetwood Mac'
8,'Prince and the Revolution'
9,'Bob Dylan'
10,'Lauryn Hill'
11,'Michael Jackson'
12,'Aretha Franklin'
13,'The Rolling Stones'
14,'Public Enemy'
15,'The Clash'
16,'Kanye West'
17,'Kendrick Lamar'

albumID,album_name,album_release_year,album_genre,album_artistID
1,'What's Going On',1971,'soul',1
2,'Pet Sounds',1966,'pop',2
3,'Blue',1971,'folk',3
4,'Songs in the Key of Life',1976,'funk',4
5,'Abbey Road',1969,'rock',5
6,'Nevermind',1991,'rock',6
7,'Rumours',1977,'rock',7
8,'Purple Rain',1984,'funk',8
9,'Blood on the Tracks',1975,'rock',9
10,'The Miseducation of Lauryn Hill',1998,'r&b',10
11,'Revolver',1966,'rock',5
12,'Thriller',1982,'pop',11
13,'I Never Loved a Man the Way I Love You',1967,'soul',12
14,'Exile on Main Street',1972,'rock',13
15,'It Takes a Nation of Millions to Hold Us Back',1988,'rap',14
16,'London Calling',1979,'rock',15
17,'My Beautiful Dark Twisted Fantasy',2010,'rap',16
18,'Highway 61 Revisited',1965,'rock',9
19,'To Pimp a Butterfly',2015,'rap',17
```

## Requirements

### Deliverable 1 - Data Definition Language (12 Points)
Review the given relational schema for tables **ARTIST** and **ALBUM**.  Convert the database schema into JSON using the data for ALBUM and ARTIST.  Consider using a syntax validator tool such as [https://jsonchecker.com/](https://jsonchecker.com/) to assist you in writing valid JSON. When documenting your code within the README.md file use the markdown syntax that allows for code to be included in your README.md file.  An example of how to implement coding markdown is listed below.  
```json
  {
      "title": "Lab 4: From Relational Schema to Document Databases",
      "point_value": 15
  }
```
  1. Proper JSON Syntax is used to format JSON data
  2. JSON Object is properly structured to represent a one-to-many relationship between **ARTIST** and **ALBUM**.
  3. All 17 JSON objects are reflected in README.md file
  4. When drafting your JSON objects, you do not need to include the artistID.

### Deliverable 2 - Reflection on relational and non-relational database schemas (3 Points)
Reflect on the differences between relational and non-relational database schemas. Consider the advantages and disadvantages of using a document-based database like MongoDB for the given data and document your reflections within this repository README.md file. 
  1. Reflections include 2 or more paragraphs
  2. Thoughtful considerations given to analysis of relational and non-relational database schemas.


## Submission Guidelines

For this lab, you will only need to update your repository README.md file with the responses for both Deliverable 1 and 2.
Once you have completed both deliverables above, you will need to submit the link to your repository for lab4 prior to the due date and time listed. 


## Lab Resources
- [Introduction to JSON Workshop slide deck](https://instructorc.github.io/site/slides/presentation/api.html)
- [JSON Schema Examples Tutorial](https://www.mongodb.com/basics/json-schema-examples)

---

# My Lab 4 Submission – Bilal Ahmed

## Deliverable 1 – ARTIST and ALBUM as JSON

I converted the two tables into one JSON array. Each of the 17 objects is an **artist**, and that artist's albums are **embedded** inside it in an `albums` array. This shows the one-to-many relationship (one artist has one or many albums). Because each album sits inside its artist, the `artistID` and the `album_artistID` foreign key are not needed. The Beatles and Bob Dylan each have two albums in their array; everyone else has one.

```json
[
  {
    "artistName": "Marvin Gaye",
    "albums": [
      {
        "album_name": "What's Going On",
        "album_release_year": 1971,
        "album_genre": "soul"
      }
    ]
  },
  {
    "artistName": "The Beach Boys",
    "albums": [
      {
        "album_name": "Pet Sounds",
        "album_release_year": 1966,
        "album_genre": "pop"
      }
    ]
  },
  {
    "artistName": "Joni Mitchell",
    "albums": [
      {
        "album_name": "Blue",
        "album_release_year": 1971,
        "album_genre": "folk"
      }
    ]
  },
  {
    "artistName": "Stevie Wonder",
    "albums": [
      {
        "album_name": "Songs in the Key of Life",
        "album_release_year": 1976,
        "album_genre": "funk"
      }
    ]
  },
  {
    "artistName": "The Beatles",
    "albums": [
      {
        "album_name": "Abbey Road",
        "album_release_year": 1969,
        "album_genre": "rock"
      },
      {
        "album_name": "Revolver",
        "album_release_year": 1966,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Nirvana",
    "albums": [
      {
        "album_name": "Nevermind",
        "album_release_year": 1991,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Fleetwood Mac",
    "albums": [
      {
        "album_name": "Rumours",
        "album_release_year": 1977,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Prince and the Revolution",
    "albums": [
      {
        "album_name": "Purple Rain",
        "album_release_year": 1984,
        "album_genre": "funk"
      }
    ]
  },
  {
    "artistName": "Bob Dylan",
    "albums": [
      {
        "album_name": "Blood on the Tracks",
        "album_release_year": 1975,
        "album_genre": "rock"
      },
      {
        "album_name": "Highway 61 Revisited",
        "album_release_year": 1965,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Lauryn Hill",
    "albums": [
      {
        "album_name": "The Miseducation of Lauryn Hill",
        "album_release_year": 1998,
        "album_genre": "r&b"
      }
    ]
  },
  {
    "artistName": "Michael Jackson",
    "albums": [
      {
        "album_name": "Thriller",
        "album_release_year": 1982,
        "album_genre": "pop"
      }
    ]
  },
  {
    "artistName": "Aretha Franklin",
    "albums": [
      {
        "album_name": "I Never Loved a Man the Way I Love You",
        "album_release_year": 1967,
        "album_genre": "soul"
      }
    ]
  },
  {
    "artistName": "The Rolling Stones",
    "albums": [
      {
        "album_name": "Exile on Main Street",
        "album_release_year": 1972,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Public Enemy",
    "albums": [
      {
        "album_name": "It Takes a Nation of Millions to Hold Us Back",
        "album_release_year": 1988,
        "album_genre": "rap"
      }
    ]
  },
  {
    "artistName": "The Clash",
    "albums": [
      {
        "album_name": "London Calling",
        "album_release_year": 1979,
        "album_genre": "rock"
      }
    ]
  },
  {
    "artistName": "Kanye West",
    "albums": [
      {
        "album_name": "My Beautiful Dark Twisted Fantasy",
        "album_release_year": 2010,
        "album_genre": "rap"
      }
    ]
  },
  {
    "artistName": "Kendrick Lamar",
    "albums": [
      {
        "album_name": "To Pimp a Butterfly",
        "album_release_year": 2015,
        "album_genre": "rap"
      }
    ]
  }
]
```

## Deliverable 2 – Reflection: Relational vs. Non-Relational Schemas

In a relational database like MySQL, ARTIST and ALBUM are two separate tables. The ALBUM table points back to ARTIST through the `album_artistID` foreign key, and if I want to see an artist with all of their albums I have to write a JOIN. The schema is also fixed, so every row in a table has the same columns whether it needs them or not. In a document database like MongoDB, the same data is stored as one document per artist with the albums nested inside it. There is no join and no foreign key, the related data just lives together in one place.

For this music data I think the biggest advantage of MongoDB is that it fits the hierarchy really well. An artist and their albums are naturally a parent and children, so one read gives me everything about that artist. It also handles varying metadata better. If later some albums need extra details like a producer, a track list, or awards, I can add them only to the albums that have them without changing a table structure for every row.

The biggest disadvantage is data duplication. If two artists worked on the same album, that album would have to be copied into both artist documents, and if something changes, like renaming the genre "r&b" to "R&B", I would have to update it in many places and could miss one. That's exactly the problem normalization was solving in the relational model. It's also harder to ask questions across all albums, like "show me every rock album," because the albums are buried inside each artist. So for a small catalog where we mostly look up an artist and their albums, MongoDB works well, but if the data had a lot of shared relationships and frequent updates I would lean towards a relational schema.
