# Moovie API

## Movies:

### List movies:
<table>
    <tr>
        <td>GET /movies</td>
    </tr>
</table>

**RESPONSE:**
```
Status: 200 OK
```
```
[
    {
        "title": "The Lord of the Rings: The Fellowship of the Ring",
        "tagline": "One ring to rule them all",
        "overview": "The future of civilization rests in the fate of the One Ring, which has been lost for centuries. Powerful forces are unrelenting in their search for it. But fate has placed it in the hands of a young Hobbit named Frodo Baggins (Elijah Wood), who inherits the Ring and steps into legend. A daunting task lies ahead for Frodo when he becomes the Ringbearer - to destroy the One Ring in the fires of Mount Doom where it was forged.",
        "release_date": "2002-01-04",
        "poster_url": "https://m.media-amazon.com/images/M/MV5BN2EyZjM3NzUtNWUzMi00MTgxLWI0NTctMzY4M2VlOTdjZWRiXkEyXkFqcGdeQXVyNDUzOTQ5MjY@._V1_.jpg",
        "backdorp_url": "https://m.media-amazon.com/images",
        "imdb_id": "3782"
    },
    {
        "title": "The Lord of the Rings: The Two Towers",
        "tagline": "A New Power Is Rising. The Battle for Middle-earth Begins! The fellowship is broken.",
        "overview": "The sequel to the Golden Globe-nominated and AFI Award-winning The Lord of the Rings: The Fellowship of the Ring, The Two Towers follows the continuing quest of Frodo (Elijah Wood) and the Fellowship to destroy the One Ring. Frodo and Sam (Sean Astin) discover they are being followed by the mysterious Gollum. Aragorn (Viggo Mortensen), the Elf archer Legolas and Gimli the Dwarf encounter the besieged Rohan kingdom, whose once great King Theoden has fallen under Saruman's deadly spell.",
        "release_date": "2003-01-03",
        "poster_url": "https://images-na.ssl-images-amazon.com/images/I/81eqQvveI6L._AC_SY741_.jpg",
        "backdorp_url": "https://images-na.ssl-images-amazon.com/images/",
        "imdb_id": "8393"
    },
    {
        "title": "The Lord of the Rings: The Return of the King",
        "tagline": "The eye of the enemy is moving.",
        "overview": "The culmination of nearly 10 years' work and conclusion to Peter Jackson's epic trilogy based on the timeless J.R.R. Tolkien classic, The Lord of the Rings: The Return of the King presents the final confrontation between the forces of good and evil fighting for control of the future of Middle-earth. Hobbits Frodo and Sam reach Mordor in their quest to destroy the `one ring', while Aragorn leads the forces of good against Sauron's evil army at the stone city of Minas Tirith.",
        "release_date": "2003-12-26",
        "poster_url": "https://images-na.ssl-images-amazon.com/images/I/71X6YzwV0gL._AC_SY741_.jpg",
        "backdorp_url": "https://images-na.ssl-images-amazon.com/images",
        "imdb_id": "6152"
    }
]
```

### Get movie:
<table>
    <tr>
        <td>GET /movies/:movie_id</td>
    </tr>
</table>

**RESPONSE:**
```
Status: 200 OK
```
```
{
    "title": "The Lord of the Rings: The Fellowship of the Ring",
    "tagline": "One ring to rule them all",
    "overview": "The future of civilization rests in the fate of the One Ring, which has been lost for centuries. Powerful forces are unrelenting in their search for it. But fate has placed it in the hands of a young Hobbit named Frodo Baggins (Elijah Wood), who inherits the Ring and steps into legend. A daunting task lies ahead for Frodo when he becomes the Ringbearer - to destroy the One Ring in the fires of Mount Doom where it was forged.",
    "release_date": "2002-01-04",
    "poster_url": "https://m.media-amazon.com/images/M/MV5BN2EyZjM3NzUtNWUzMi00MTgxLWI0NTctMzY4M2VlOTdjZWRiXkEyXkFqcGdeQXVyNDUzOTQ5MjY@._V1_.jpg",
    "backdorp_url": "https://m.media-amazon.com/images",
    "imdb_id": "3782",
    "video": {
        "size": 144,
        "type": ".mp4",
        "url": "www.youtube.com/jHKJDHSFSDJKH"
    }
} 
```

## Lists:

### Get user lists:
<table>
    <tr>
        <td>GET /users/:user_id/lists</td>
    </tr>
</table>

**RESPONSE:**
```
Status: 200 OK
```
```
[
    {
        "name": "My first list",
        "description": "This is my first movies list",
        "public": false
    },
    {
        "name": "A list",
        "description": "This a empty list",
        "public" : false
    }
]
```

### Create list:
<table>
    <tr>
        <td>POST /users/:user_id/lists</td>
    </tr>
</table>

**INPUT:**

|     Name      |     Type      |   Descrpition  |
| ------------- | ------------- | -------------- | 
| `name`          | `string`        | A `name` for this list.|
| `description`   | `string`        | A `description` for this list.|
| `public`        | `boolean`       | The `state` of the list. When true, the gist will be `public` and available for anyone to see. When false, the gist will be `private` and not available for anyone to see.|

**EXAMPLE:**
```
{
     "name": "Test List",
     "description": "This is a test list ",
     "public": true
}
```
**RESPONSE:**
```
Status: 201 Created
```
```
{
     "name": "Test List",
     "description": "This is a test list",
     "public": true
}
```
### Show list:
<table>
    <tr>
        <td>GET /users/:user_id/lists/:list_id</td>
    </tr>
</table>

**RESPONSE:**
```
Status: 200 OK
```
```
{
    "name": "My first list",
    "description": "The list",
    "public": true
}
```

### Update list:
<table>
    <tr>
        <td>PUT /users/:user_id/lists/:list_id</td>
    </tr>
</table>

**EXAMPLE:**
```
{
     "name": "Updated List",
     "description": "This list is updated",
     "public": false
}
```
**RESPONSE:**
```
Status: 200 OK
```
```
{
     "name": "Updated List",
     "description": "This list is updated",
     "public": false
}
```

### Delete list:
<table>
    <tr>
        <td>DELETE /users/:user_id/lists/:list_id</td>
    </tr>
</table>

**RESPONSE:**

`Status: 204 No Content`

### Add movie to list:
<table>
    <tr>
        <td>PUT users/:user_id/lists/:list_id/movies</td>
    </tr>
</table>

**EXAMPLE:**
```
{
    "title": "The Lord of the Rings: The Return of the King",
    "tagline": "The eye of the enemy is moving.",
    "overview": "The culmination of nearly 10 years' work and conclusion to Peter Jackson's epic trilogy based on the timeless J.R.R. Tolkien classic, The Lord of the Rings: The Return of the King presents the final confrontation between the forces of good and evil fighting for control of the future of Middle-earth. Hobbits Frodo and Sam reach Mordor in their quest to destroy the `one ring', while Aragorn leads the forces of good against Sauron's evil army at the stone city of Minas Tirith.",
    "release_date": "2003-12-26",
    "poster_url": "https://images-na.ssl-images-amazon.com/images/I/71X6YzwV0gL._AC_SY741_.jpg",
    "backdorp_url": "https://images-na.ssl-images-amazon.com/images",
    "imdb_id": "6152",
    "video": {
        "size": 178,
        "type": ".mp4",
        "url": "www.youtube.com/ldhkjhfe738628hf23"
    }
}
```

**RESPONSE:**
```
Status: 200 OK
```
```
{
    "title": "The Lord of the Rings: The Return of the King",
    "tagline": "The eye of the enemy is moving.",
    "overview": "The culmination of nearly 10 years' work and conclusion to Peter Jackson's epic trilogy based on the timeless J.R.R. Tolkien classic, The Lord of the Rings: The Return of the King presents the final confrontation between the forces of good and evil fighting for control of the future of Middle-earth. Hobbits Frodo and Sam reach Mordor in their quest to destroy the `one ring', while Aragorn leads the forces of good against Sauron's evil army at the stone city of Minas Tirith.",
    "release_date": "2003-12-26",
    "poster_url": "https://images-na.ssl-images-amazon.com/images/I/71X6YzwV0gL._AC_SY741_.jpg",
    "backdorp_url": "https://images-na.ssl-images-amazon.com/images",
    "imdb_id": "6152",
    "video": {
        "size": 178,
        "type": ".mp4",
        "url": "www.youtube.com/ldhkjhfe738628hf23"
    }
}
```

### Remove movie from list:
<table>
    <tr>
        <td>DELETE /users/:user_id/lists/:list_id/movies/:movie_id</td>
    </tr>
</table>

**RESPONSE:**

`Status: 204 No Content`

## Genres:

### Get genres:
<table>
    <tr>
        <td>GET /genres/</td>
    </tr>
</table>

**RESPONSE:**
```
Status: 200 OK
```
```
[
    {
        "name": "Action"
    },
    {
        "name": "Comedy"
    },
    {
        "name": "Drama"
    },
    {
        "name": "Fantasy"
    },
    {
        "name": "Horror"
    },
    {
        "name": "Mystery"
    },
    {
        "name": "Romance"
    },
    {
        "name": "Thriller"
    }
]
```

## User profile:

### Get user profile:
<table>
    <tr>
        <td>GET /users/:user_id</td>
    </tr>
</table>

**RESPONSE:**
```
Status: 200 OK
```
```
{
    "email": "joelalagarcia@gmail.com",
    "full_name": "Joel Alayon",
    "photo_path": "https://d17dednewomw88.cloudfront.net/assets/images/team/joel-alayon-d5e949a8.jpg",
    "password_salt": "false_password",
    "password_hash": "HD72E82ND2JHFDS78SDJ3",
    "lists": [
        {
             "name": "My first list",
             "description": "This is my first movies list",
             "public": false
        },
        {
             "name": "A list",
             "description": "This a empty list",
             "public" : false
        }
    ]
}
```

### Update user profile:
<table>
    <tr>
        <td>PUT /users/:user_id</td>
    </tr>
</table>

**EXAMPLE:**
```
{
    "email": "joelalagarcia@gmail.com",
    "full_name": "Joel Alayon"
}
```

**RESPONSE:**
```
Status: 200 OK
```
```
{
    "email": "joelalagarcia@gmail.com",
    "full_name": "Joel Alayon"
}
```

### Upload user photo:
<table>
    <tr>
        <td>PUT /users/:user_id/photo_path</td>
    </tr>
</table>

**EXAMPLE:**
```
{
    "photo_path": "https://tanzolymp.com/images/default-non-user-no-photo-1.jpg",
}
```

**RESPONSE:**
```
Status: 200 OK
```
```
{
    "photo_path": "https://tanzolymp.com/images/default-non-user-no-photo-1.jpg",
}
```

### Delete user photo:
<table>
    <tr>
        <td>DELETE /users/:user_id/photo_path</td>
    </tr>
</table>

**RESPONSE:**

`Status: 204 No Content`
