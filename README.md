## How to run

Navigate to http://localhost:8080/graphiql or your custom URL defined in gradle.properties.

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

## Reference

[GraphQL Java with Spring](https://www.graphql-java.com/tutorials/getting-started-with-spring-boot/)