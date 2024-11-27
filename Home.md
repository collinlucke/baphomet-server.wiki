## Welcome to the baphomet‐server wiki!

The Baphomet Movie Rating system is a web application that allows its user community to rate the best-itude of movies using a unique methodology. At the moment, the application displays a list of films that show the details of the movie selected in the list. The user can also create new and edit existing movies when authenticated via the login page. This repo concerns the server/backend functionality for authentication and fetching data from a MongoDB.   

## Tech stack

### <u>Apollo Server</u>
A server utility used with Node.js/Express to define request and return data through a GraphQL schema connecting to a MongoDB. It utilizes resolvers to manage the data passed to and from the client. [Apollo Server Docs](https://www.apollographql.com/docs/apollo-server)

### <u>MongoDB Altas</u>
A managed NoSQL database that is used to store data for all the things. The data is stored in a JSON format and works well with this project. [MongoDB Atlas Docs](https://www.mongodb.com/docs/atlas/)

**_TODO_:** Covert to a self-hosted database

### <u>JavaScrip and TypeScript</u>
Currently, the project is mostly written in vanilla JavaScript

**_TODO_:** Covert all code to TypeScript

### <u>JSON Web Tokens (JWT)</u>
JWTs are used for authentication. When an account is created, a JWT is generated from the user's password using `bcrypt` and stored in MongoDB as well as the browser's localStorage. This token is added to the header of each request and is verified by comparing the passed-in token to the token set in the DB. Currently, authentication is required for the following requests: `updateMovie`, `addMovie`, `deleteMovie`, and `checkAuth`*. [JWT Docs](https://jwt.io/introduction)

*`checkAuth` is primarily used to check for authentication when navigating to certain routes in the client.

### <u>Docker Compose & GitHub Actions</u>
Makes it easy to containerize the application and deploy it to the server machine. The [GitHub Action workflow](https://github.com/collinlucke/baphomet-server/blob/master/.github/workflows/cicd.yml) pushes the Docker image to Docker Hub. The action runner on the server machine pulls it down, stops the container, rebuilds from the updated image, and restarts it. [Docker Compose Docs](https://docs.docker.com/compose/) | [GitHub Actions Docs](https://docs.github.com/en/actions)

## API Reference

### Queries
**<u>getAllMovies(limit, searchTerm)</u>**

_Returns an array of [`Movie`](#movie) objects_

 
| Property     | Type    | Req.| Default | Comments               |                                                                                         
|:---          |:---     |---  |:---     |:---                    |                                                                                         
| `limit`      | Int     | ❌  | 100     | The number of movies to return per page                                                                                     
| `serchTerm`  | String  | ❌  | ''      | Returns movies whose `title` contains any part of the term. |

<br/>

**<u>getMovie(id)</u>**

          
<br/>




### Schemas

### `Movie`
_Object that represents all the data for a single movie in the `movies` database collection_

| Property        | Type    | Comments                                                                                                        |
|:---             |:---     |:---                                                                                                             |
| `id`            | ID      | The id of the movie object.                                                                                     
| `title`         | String  | The English title of the movie |
| `releaseDate`   | String  | The date of the movie's release in YYYY-MM-DD format. Shows up in MM/DD/YYYY format in the Movie's details page | 
| `rated`    | String  | The MPA (formerly MPAA) content rating. | 
| `poster`   | String  | URL to the location of the movie poster. |
| `fullplot` | String  | The complete synopsis of the movie's plot. (there may potentially be a) | 

<br/>

### `User`
_Object that contains all the data for a single user in the `users` database collection_

| Property        | Type    | Comments                                                                                                        |
|:---             |:---     |:---                                                                                                             |
| `id`            | ID      | The id of the use object.                                                                                     
| `email`         | String  | The email address of a user. Used as the login name. |
| `password`      | String  | The JWT used to compare to the token passed back as part of any query or mutation that requires authentication  |

<br/>

### `AuthToken`
_Returns validated authentication token_

| Property    | Type        | Comments                    |
|:---         |:---         |:---                         |                                                                                    
| `token`     | String      | The token sent back to the client on a `login` or `signUp` request |           

<br/>

### `CheckAuth`
_Return value for `isValid` for any action that requires authentication_

| Property        | Type        | Comments                  |
|:---             |:---         |:---                       |
| `isValid`       | Boolean     | Return true if a token is valid |


<!-- ✅ -->
