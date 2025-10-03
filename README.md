```
query authorDetails {
    authorById(id: "author-2") {
        id
        firstName
        lastName
    } 
}

query bookDetails {
    bookById(id: "book-2") {
        id
        name
        pageCount
        author {
            id
            firstName
            lastName
        }
    }
}
```