## Welcome to the baphomet‐server wiki!

The Baphomet Movie Rating system is a web application that allows its user community to rate the best-itude of movies using a unique methodology. At the moment, the application displays a list of films that show the details of the movie selected in the list. The user can also create new and edit existing movies when authenticated via the login page. This repo concerns the server/backend functionality for authentication and fetching data from a MongoDB

<br/>

## Tech stack

### Apollo Server
A server utility used with Node.js/Express to define request and return data through a GraphQL schema connecting to a MongoDB Atlas instance. [Apollo Server Docs](https://www.apollographql.com/docs/apollo-server)

---

### MongoDB Altas
A managed NoSQL database that is used to store data for all the things in a JSON-like format from the instance's `baphy` database. [MongoDB Atlas Docs](https://www.mongodb.com/docs/atlas/)

**_TODO_:** Covert to a self-hosted database

---

### JavaScrip and TypeScript
Currently, the project is mostly written in vanilla JavaScript

**_TODO_:** Covert all code to TypeScript

---

### JSON Web Tokens (JWT)
JWTs are used for authentication. When an account is created, a JWT is generated from the user's password using `bcrypt` and stored in the MongoDB `user` collection as the `password` value for the new [User](#user) object as well as the browser's `localStorage`. Logging in refreshes the token's timer. This token is added to the header of each request and is verified by comparing the passed-in token to the token set in the database. Currently, authentication is required for the following requests: `updateMovie`, `addMovie`, `deleteMovie`, and `checkAuth`. [JWT Docs](https://jwt.io/introduction)

---

### Docker Compose & GitHub Actions
Makes it easy to containerize the application and deploy it to the server machine. The [GitHub Action workflow](https://github.com/collinlucke/baphomet-server/blob/master/.github/workflows/cicd.yml) pushes the Docker image to Docker Hub. The action runner on the server machine pulls it down, stops the container, rebuilds from the updated image, and restarts it. [Docker Compose Docs](https://docs.docker.com/compose/) | [GitHub Actions Docs](https://docs.github.com/en/actions)

<br/>

## API Reference

### Queries
**<u>getAllMovies(limit, searchTerm)</u>**

_Returns an array of [`Movie`](#movie) entries_
 
| Parameter     | Type    | Req.| Default        | Comments                                 |                                                                                         
|:---           |:---     |---  |:---            |:---                                      |                                                                                         
| `limit`       | Int     | ❌  | 100            | The number of movies to return per page  |
| `serchTerm`   | String  | ❌  | `empty string` | Returns movies whose `title` contains any part of the term. No term will return all movies. |

<br/>

**<u>getMovie(id)</u>**

_Retruns a single [`Movie`](#movie) entry_

| Parameter | Type    | Req.| Default | Comments               |                                                                                         
|:---       |:---     |---  |:---     |:---                    |                                                                                         
| `id`      | ID      |✅   | `none`  | The id of the movie to be fetched

          
<br/>

**<u>checkAuth(token)</u>**

_Retrun an [`CheckAuth`](#checkauth) object or a 401 (Unauthorized) error_

| Parameter | Type    | Req.| Default | Comments               |                                                                                         
|:---       |:---     |---  |:---     |:---                    |                                                                                         
| `token`   | String  |❌   | `none`  | The `baphomet-token` stored in the browser's `localStorage`. |

<br/>

### Mutations
**<u>addMovie(title, rated, releaseDate, fullplot, poster)</u>**

_Creates a [`Movie`](#movie) entry_
 
| Parameter     | Type    | Req.| Default        | Comments                                 |                                                                                         
|:---           |:---     |---  |:---            |:---                                      |                                                                                         
| `title`       | String  | ✅  | _undefined_    | The English title of the movie           |
| `rated`       | String  | ❌  | _undefined_    | The MPA (formerly MPAA) content rating.  |
| `releaseDate` | String  | ❌  | _undefined_    | The date of the movie's release stored in YYYY-MM-DD format. Shows up in MM/DD/YYYY format in the Movie's details page. |
| `fullplot`    | String  | ❌  | `blank string` | The complete synopsis of the movie's plot. (there may potentially be an abbreviated version at some point.)   |
| `poster`      | String  | ❌  | _undefined_    | URL to the location of the movie poster. |

<br/>

**<u>updateMovie(id, title, releaseDate, rater, poster, fullplot)</u>**

_Creates a [`Movie`](#movie) entry_

| Parameters    | Type    | Req. | Default            | Comments                 |
|:---           |:---     |---   |:---                |:---                      
| `id`          | ID      | ✅   | null               | The id of the movie being updated. |                                                                                     
| `title`       | String  | ❌   | null               | The English title of the movie. |
| `releaseDate` | String  | ❌   | null               | The date of the movie's release saved in YYYY-MM-DD format. Shows up in MM/DD/YYYY format in the Movie's details page.| 
| `rated`       | String  | ❌   | null               | The MPA (formerly MPAA) content rating.| 
| `poster`      | String  | ❌   | null               | URL to the location of the movie poster.|
| `fullplot`    | String  | ❌   | `blank string`     | The complete synopsis of the movie's plot. (there may be an abbreviated version at some point.) |

<br/>

**<u>deleteMovie(id)</u>**

_Deletes an entry from the `movies` collection. Return a boolean with `true` for success and `false` for a failure._

| Parameter     | Type    | Req. | Default            | Comments                 |
|:---           |:---     |---   |:---                |:---                      
| `id`          | ID      | ✅   | null               | The id of the movie being updated. |

<br/>

**<u>login(id)</u>**

_Logins in a user if that user exists in th database_

| Parameter     | Type    | Req. | Default            | Comments                 |
|:---           |:---     |---   |:---                |:---                      
| `email`       | String  | ✅   | `blank string`     | The email address associated with a users account.| 
| `password`    | String  | ✅   | `blank string`     | The original password used when the account was created. It be encrypted and compared to the token saved as the password in the batabase.| 



 
<br/>

### Return Values

### `Movie`
_Object that represents all the data for a single movie in the `movies` database collection_

| Property        | Type    | Comments                                                                                                        |
|:---             |:---     |:---                                                                                                             |
| `id`            | ID      | The id of the movie object.                                                                                     
| `title`         | String  | The English title of the movie |
| `releaseDate`   | String  | The date of the movie's release saved in YYYY-MM-DD format. Shows up in MM/DD/YYYY format in the Movie's details page.| 
| `rated`         | String  | The MPA (formerly MPAA) content rating.  | 
| `poster`        | String  | URL to the location of the movie poster. |
| `fullplot`      | String  | The complete synopsis of the movie's plot. (there may be an abbreviated version at some point.) | 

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
_Return value for `isValid` or an 401 (Unauthorized) error for any action that requires authentication_

| Property        | Type        | Comments                  |
|:---             |:---         |:---                       |
| `isValid`       | Boolean     | Return true if a token is valid. If not, a 401 (Unauthorized) error will return to display an error modal |
