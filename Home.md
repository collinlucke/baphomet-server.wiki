# Welcome to the baphomet-server wiki!

## Tech stack

### Apollo Server

To paraphrase the [Docs](https://www.apollographql.com/docs/apollo-server):

Apollo Server is an open-source GraphQL server that's designed to be a flexible, production-ready solution for creating and serving GraphQL APIs. It is built to focus on performance, simplicity, and integration with various data sources and services. Key features of Apollo Server include the ability to define a GraphQL schema, use resolvers to manage fetching data for the app, middleware integration with middleware like Express, and dev tools to play directly with the API.

Baphomet Server uses Apollo Server to create GraphQL API to connect to a MongoDB. Here’s a brief breakdown of how it integrates with this setup:

schema.graphql - A blueprint for the project data, query, and mutation structure. Example:

schema <br/>
 ­ ­↳ Query <br/>
 ­ ­ ­ ­↳ getMovie(id: ID!) <br/>
 ­ ­ ­ ­ ­ ­↳ Movie <br/>
 ­ ­ ­ ­ ­ ­ ­ ­↳ id <br/>
 ­ ­ ­ ­ ­ ­ ­ ­↳ title <br/>
 ­ ­ ­ ­ ­ ­ ­ ­↳ realeaseDate <br/>
 ­ ­ ­ ­ ­ ­ ­ ­↳ rated <br/>
 ­ ­ ­ ­ ­ ­ ­ ­↳ poster <br/>
 ­ ­ ­ ­ ­ ­ ­ ­↳ fullplot

Here the `schema` defines a `Query` object which is a collection of queries used to get data from MongoDB. One of these is the `getMovie` query which accepts a `id` of type `ID` and is required (`!`). If the query is successful, it returns a `Movie` which is defined as having the following props and types:
* id: ID
* title: String
* releaseDate: String
* rated: string
* post: String
* fullplot: String

## API Reference

### Queries

**getAllMovies(limit, searchTerm)**

_Returns an array of `Movie` objects_

Parameters 
* `limit` (optional) - Int - The number of movies to return per page.
* `serchTerm` (optional) - String - Returns movies whose `title` contains any part of the term.

### Returned Values

### `Movie`

_Object that contains all data for each movie in the database_

* `id` - _ID_` - The id of the movie object.
* `title` - _String_ - The English title of the movie
* `releaseDate` - _String - The date of the movie's release in YYYY-MM-DD format. Shows up as MM-DD-YYYY in the Movie's details page._
* `rated` - _String_ - The MPA (formerly MPAA) content rating.
* `poster` - _String_ - URL string to where the movie poster can be found.
* `fullplot` - _String_ - The complete synopsis os the movie's plot.
***
### `User`

_Object that contains all data for each user's profile_







