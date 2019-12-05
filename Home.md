Welcome to the Cursor wiki!
The cursor is a piece of data, generally some kind of ID, that represents a location in a paginated list. So to fetch more data, we need two parameters:
The cursor to start with, and
The number of items (could be fixed)

example of Pagination
GET https://meta.discourse.org/latest.json?page=2

{
  latest(page: 2) {
    title,
    category {
      name
    }
  }
}

Base cursor specification:

A connection is a paginated field on an object — for example, the friends field on a user or the comments field on a blog post.
An edge has metadata about one object in the paginated list, and includes a cursor to allow pagination starting from that object.
A node represents the actual object you were looking for.
pageInfo lets the client know if there are more pages of data to fetch. In the Relay specification, it doesn’t tell you the total number of items, because the client cache doesn’t need that info. It would be up to the developer to expose that information through another field.

example of cursor 
// Front page
https://www.reddit.com/
// Next...
https://www.reddit.com/?count=25&after=t3_49i88b

{
  latest(after: 153135, count: 25) {
    cursors {
      after
    },
    posts {
      title,
      category {
        name
      }
    }
  }
}

In this case, the page size is always fixed to 25, so that isn’t part of the URL. The count field is actually just cosmetic and tells the UI where to count from for the post numbers on the left. 
Курсор должен иметь какие-то метаданные, на основание которых можно идентифицировать его позицию, это может быть timestamp и видимость
every item in the paginated list has its own cursor
This means that, if we want to, we can ask for 10 friends starting from the middle of the list we last fetched.

Cursir Specification
A connection is a paginated field on an object — for example, the friends field on a user or the comments field on a blog post.
An edge has metadata about one object in the paginated list, and includes a cursor to allow pagination starting from that object.
A node represents the actual object you were looking for.
pageInfo lets the client know if there are more pages of data to fetch. In the Relay specification, it doesn’t tell you the total number of items, because the client cache doesn’t need that info. It would be up to the developer to expose that information through another field.