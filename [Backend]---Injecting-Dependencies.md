## Introduction

In order to somewhat emulate **Dependency Injection** (DI) in the backend, we are using a package called [inversify](https://github.com/inversify/InversifyJS). This package allows us to "bind" a given instantiation of a class to a symbol or unique identifier. This allows us to query (retrieve) for the instantiation of the class wherever we want and however many times we want while only setting the binding in 1 place.

## But Why?
1. Rather than having each portion of the program decide the implementation details, the logic for that is abstracted out into a separate container. For instance, take a Database of users. A database can be implemented in tons of different ways (Mongo vs Dynamo vs SQL Server vs Postgres, etc). However, our application (API) only needs to know that something exists for get()-ting users (among other things). The implementation details of how this is done **should not** matter to the module that needs to call `getUsers`. All that module requires is a database with an implementation of `getUsers` that it can call and expect the same type of content back. In that way, all implementations for our User DB require the same input and output. But how each implementation does the retrieving of the users and parses it is up to the implementation itself. We have abstracted out the need for implementation details on our application's modules!
2. Let's say we want to change our user DB from Mongo to Dynamo. Doing so with Inversify is easy! All we have to do in our application is create the actual user database implementation that implements the needed operations (like getting users) and switch the binding for the User Database from the Mongo implementation to the Dynamo implementation!
3. Extending on the point above, let's say during development you might want to use a mock database (or in-memory one) and in production you want to use a SQL one. With Inversify and our setup, you can define different "stages" (dev, alpha, beta, prod, etc) to have different bindings for the same abstraction (like the user database). This allows us to also change the bindings for testing easily.

## When should I make a new "dependency"/binding
It's helpful to make new bindings when you might currently or in the future want different versions/implementations of the same concept (like a user database). Apart from the Database example, let's discuss how to implement validating user sessions for our application.

User session validation can be done in a variety of ways: session cookies, application-produced JWTs, Amplify tokens, etc. Because of this, at some point we may want to switch out how user session validation is done. In any implementation, our application user validation process still needs to be able to retrieve a user, validate that user has permission for something, and pass along that user. For session cookies, this may involve looking up the given session cookie in the request in a cookie store and verifying the cookie is OK. For JWTs, it would involve checking the signature of the JWT and making sure it's not expired. The request itself just needs to be verified, though. Thus this is a good case for making the user session validation implementation a dependency that can be retrieved from the container instead of being hard-coded in many places.

## How do I use a "dependency"/binding?
1. Call `container.get<INTERFACE/ABSTRACT CLASS>(TYPES.<type defined in `types.ts`)`
   - So like `container.get<IUserDB>(Types.UserDatabase)`

That's it!

1. In the file you want it

## How do I make a new "dependency"/binding?

1. Create an interface/abstract class for the general type of your dependency (so like IUserDatabase for an implementation maybe called SqlUserDatabase)
1. Create an implementation of your dependency (so the SqlUserDatabase in reference to prior step). Decorate your class with the `@injectable` decorator from inversify.
1. Add an `import reflect-metadata` into the implementation file
1. Go to the `types.ts` file in the backend and make a new symbol for your dependency
1. Go to the `inversify.config.dev.ts` in `src/env` and:
   - If it's a new type of binding, make a new `ContainerModule` and bind the implementation you want to the new "type" you just made in step 1
   - If it's not a new type of binding, add the dependency binding in the same way as described above to the existing `ContainerModule`
   - **NOTE**: If you want to bind multiple "types" to the same instantiation of something, you can bind using the `toService` and pass the "type"
1. Go to the `provider.ts` file in `src/env/__mocks__`. This is the Jest mock for the bindings. Add just the binding to the container in the same way it's done in that file already with your new type-binding implementation you want for Jest.
   - It is recommended to setup function calls here as `jest.fn()` so that they can be easily mocked for unit testing