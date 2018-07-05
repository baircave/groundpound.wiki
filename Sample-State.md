```javascript
{
  "entities": {
    "tracks": {
      1: {
        "id": 1, 
        "artwork_img_url": "http://artwork.com/art1",
        "description": "made this track in 20 minutes",
        "title": "Quickie",
        "artist_id": 1,
        "track_url": "http://tracks.com/track1",
        "download_url": "http://tracks.com/track1/start_download",
        "comment_ids": [
          1,
          2,
          3
          ]
      }
    },
    "users": {
      1: {
        "id": 1,
        "username": "Justice",
        "nickname": "Justice",
        "location": "Paris, France",
        "bio": "Oui are justice",
        "cover_img_url": "http://coverphotos.com/cover1",
        "profile_img_url": "http://profilephotos.com/profile1",
        "track_ids": [
          1,
          2,
          3
          ]
      }
    },
    "comments": {
      1: {
        "id": 1, 
        "track_id": 1, 
        "body": "I first heard this track in a movie",
      },
      2: {
        "id": 2,
        "track_id": 1,
        "parent_comment_id": 1,
        "body": "This song's never been in a movie"
      }
    }
  },
  "ui": {
    "loading": true/false
  },
  "errors": {
    "login": ["Incorrect username/password combination"],
    "trackForm": ["Track title cannot be blank"],
  },
  "session": { "currentUserId": 1 }
}
```