```
{
  entities: {
    users: {
      "1": {
         "id": 1,
         "username": "moviebuff",
         "email": "mooover@fake.com",
         "session_token": "AKSDIOWN1N5N1MNA091381",
       }
    },
    movies: {
      "5": {
         "id": 5,
         "title": "It",
         "year": "2017",
         "runtime": 120,
         "score": 9
      }
    },
    reviews: {
      "12": {
         "id": 12,
         "movie_id": 292,
         "user_id": 10,
         "body": "great"
      }
    },
    ratings: {
      "62": {
         "id": 62,
         "movie_id": 292,
         "user_id": 10,
         "score": 8
      }
    },
    taggers: {
      "20": {
         "id": 20,
         "tag_id": 6,
         "taggerable_id": 54,
         "taggerable_type": "movies"
      }
    },
    tags: {
      "1": {
         "id": 1,
         "name": "horror"
      },
      "2": {
         "id": 2,
         "name": "comedy"
      }
    },
    people: {
      "66": {
         "id": 66,
         "name": 6,
         "birthdate": "1999-12-04 00:00:00",
      }
    },
    castcrew: {
      "4": {
         "id": 4,
         "movie_id": 12,
         "person_id": 66,
         "role": "director"
      }
    },
    medias: {
      "101": {
         "id": 101,
         "link": [link],
         "mediable_id": 66,
         "mediable_type": "people"
      }
    },
    details: {
      "2": {
         "id": 2,
         "movie_id": 48,
         "summary": "movie summary",
         "storyline": "storyline me",
         "synopsis": "synononono",
         "website": "https://fakewebsite.com",
         "box_office": 3_198_263_876_854,
         "company": "WB",
         "technical": "Dolby"
      }
    }
  ui: {
    loading: true/false
  },
  errors: {
    login: ["Incorrect username/password combination"]
  },
  session: { currentUserId: 25 }
}
```