# Moovie API

# Index
## 1-[Parameters](https://github.com/JoelAlayon123/Moovie-API/wiki#parameters)
## 2-[Movies](https://github.com/JoelAlayon123/Moovie-API/wiki#movies)
### 2.1-[List movies](https://github.com/JoelAlayon123/Moovie-API/wiki#list-movies)
### 2.2-[Get movie](https://github.com/JoelAlayon123/Moovie-API/wiki#get-movie)
## 3-[Lists](https://github.com/JoelAlayon123/Moovie-API/wiki#lists)
### 3.1-[Get users lists](https://github.com/JoelAlayon123/Moovie-API/wiki#get-user-lists)
### 3.2-[Create list]( https://github.com/JoelAlayon123/Moovie-API/wiki#create-list)
### 3.3-[Show list](https://github.com/JoelAlayon123/Moovie-API/wiki#show-list)
### 3.4-[Update list](https://github.com/JoelAlayon123/Moovie-API/wiki#update-list)
### 3.5-[Delete list](https://github.com/JoelAlayon123/Moovie-API/wiki#delete-list)
### 3.6-[Add movie to list](https://github.com/JoelAlayon123/Moovie-API/wiki#add-movie-to-list)
### 3.7-[Delete movie from list]( https://github.com/JoelAlayon123/Moovie-API/wiki#remove-movie-from-list)
## 4-[Genres](https://github.com/JoelAlayon123/Moovie-API/wiki#genres)
### 4.1-[Get genres](https://github.com/JoelAlayon123/Moovie-API/wiki#get-genres)
## 5-[User profile](https://github.com/JoelAlayon123/Moovie-API/wiki#user-profile)
### 5.1-[Get user profile](https://github.com/JoelAlayon123/Moovie-API/wiki#get-user-profile)
### 5.2-[Update user profile](https://github.com/JoelAlayon123/Moovie-API/wiki#update-user-profile)
### 5.3-[Update user photo]( https://github.com/JoelAlayon123/Moovie-API/wiki#upload-user-photo)
### 5.4-[Delete user photo]( https://github.com/JoelAlayon123/Moovie-API/wiki#delete-user-photo)
## 6-[Response error schema](https://github.com/JoelAlayon123/Moovie-API/wiki#response-schema-error)
### 6.1-[Status: 400 Bad Request](https://github.com/JoelAlayon123/Moovie-API/wiki#status-400-bad-request)
### 6.2-[Status: 404 Not Found](https://github.com/JoelAlayon123/Moovie-API/wiki#status-404-not-found)
### 6.3-[Status: 500 Internal Server Error](https://github.com/JoelAlayon123/Moovie-API/wiki#status-500-internal-server-error)

##  Parameters 
|     Name      |     Type      |   Description   |
| ------------- | ------------- | --------------  | 
| `user_id`     |     `int`     |Identify a `user`. |
| `movie_id`    |     `int`     |Identify a `movie`.|
| `list_id`     |     `int`     |Identify a `list`. |

## Movies:

### List movies:
<table>
    <tr>
        <td>GET /movies</td>
    </tr>
</table>

**QUERY PARAMETERS:**
|     Name      |     Type      |        Required / Optional         |   Description   |
| ------------- | ------------- | -------------- | --------------  | 
|   `sort_by`      |     `string`  | `optional`               | The `sort_by` can take 2 values: `title` and `created_at`. By default it will be sorted by `title`, so there is no need to do `sort_by = title`. In case you want to sort by `release_date`, it would be like this: `sort_by = release_date`|
|   `sort_order`      |     `string`  | `optional`               | The `sort_order` can take 2 values: `asc` and `desc`. `asc` sorts in ascending order and` desc` sorts in descending order. By default, it will be sorted by `asc`, so there is no need to do `sort_order = asc`. In case you want to sort by `desc`, it would be like this: ` sort_order = desc`|
|  `page`       |   `int`       |      `optional`          |`page` receives a number indicating the page the user wants to view. Each page contains a maximum of 20 movies. If the user wanted to see page 5, it would look like this `GET movies?page = 5`|
| `title`        |      `string`         | `optional` |`title` receives the title of the movie that the user wants to filter. If the user wants to search for the movie "Titanic" would it look like this `GET movies?title=Titanic`.In case the movie does not exist it will not return anything.|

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

|     Name      |     Type      |   Description  |
| ------------- | ------------- | -------------- | 
| `name`          | `string`        | A `name` for this list.|
| `description`   | `string`        | A `description` for this list.|
| `public`        | `boolean`       | The `state` of the list. When true, the list will be `public` and available for anyone to see. When false, the list will be `private` and not available for anyone to see.|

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
Status: 204 No content
```

### Delete list:
<table>
    <tr>
        <td>DELETE /users/:user_id/lists/:list_id</td>
    </tr>
</table>

**RESPONSE:**

```
Status: 204 No content
```

### Add movie to list:
<table>
    <tr>
        <td>PUT users/:user_id/lists/:list_id/movies</td>
    </tr>
</table>

**EXAMPLE:**
```
{
    "movie_id" : 7281538
}
```

**RESPONSE:**
```
Status: 204 No content
```

### Remove movie from list:
<table>
    <tr>
        <td>DELETE /users/:user_id/lists/:list_id/movies/:movie_id</td>
    </tr>
</table>

**RESPONSE:**

```
Status: 204 No content
```

## Genres:

### Get genres:
<table>
    <tr>
        <td>GET /genres</td>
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
Status: 204 No content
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
Status: 204 No content
```

### Delete user photo:
<table>
    <tr>
        <td>DELETE /users/:user_id/photo_path</td>
    </tr>
</table>

**RESPONSE:**

```
Status: 204 No content
```
## Response error schema

### Status: 400 Bad Request
The server cannot or will not process the request due to something that is perceived to be a client error (e.g., malformed request syntax, invalid request message framing, or deceptive request routing).

**RESPONSE:**
```
{
    "message": "Bad request",
    "documentation_url": "https://github.com/JoelAlayon123/Moovie-API/wiki#status-400-bad-request"
}
```
`GET /movies/genres` Would return `400` because that path doesn't exist.

### Status: 404 Not Found
The origin server did not find a current representation for the target resource or is not willing to disclose that one exists.

**RESPONSE:**
```
{
    "message": "Not found",
    "documentation_url": "https://github.com/JoelAlayon123/Moovie-API/wiki#status-404-not-found"
}
```
`GET /users/7291` This would give an error if the server could not find what was requested.

### Status: 500 Internal Server Error
The server encountered an unexpected condition that prevented it from fulfilling the request.

**RESPONSE:**
```
{
    "message": "Internal server error",
    "documentation_url": "https://github.com/JoelAlayon123/Moovie-API/wiki#status-500-internal-server-error"
}
```
