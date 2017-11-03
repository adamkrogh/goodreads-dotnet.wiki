### Authors endpoints
##### Non-authorized client
``` csharp
// Get the author information for the given Id.
var author = await client.Authors.GetByAuthorId(authorId);

// Get the author id by specified name
var author = await client.Authors.GetAuthorIdByName(authorName);
```

### AuthorsFollowing endpoints
##### Authorized client
``` csharp
// Follow an author.
var authorFollowing = await client.AuthorsFollowing.Follow(authorId);

// Unfollow an author.
await client.AuthorsFollowing.Unfollow(authorFollowingId);

// Show author following information.
var authorFollowing = await client.AuthorsFollowing.Show(authorFollowingId);
```

### Books endpoints
##### Non-authorized client
``` csharp
// Get book information by ISBN.
var book= await client.Books.GetByIsbn(isbn);

// Get book information by Goodreads book id.
var book = await client.Books.GetByBookId(bookId);

// Get book information by book title & author name (for increased accuracy).
var book = await client.Books.GetByTitle(title, authorName);

// Gets a paginated list of books written by the given author.
var books = await client.Books.GetListByAuthorId(authorId, page);

// Search Goodreads for books.
var bookWorks = await client.Books.Search(searchTerm, page, searchField);

// Gets a single Goodreads book id for the given ISBN10 or ISBN13.
var bookId = await client.Books.GetBookIdForIsbn(isbn);

// Gets Goodreads book ids for the given ISBN10 or ISBN13.
var bookIds = await client.Books.GetBookIdsForIsbns(isbns);

// Gets work ids for the given bookIds.
var workIds = await client.Books.GetWorkIdsForBookIds(bookIds);

// Get review statistics for a list of books by ISBN10 or ISBN13.
var reviewStats = await client.Books.GetReviewStatsForIsbns(isbns);
```
