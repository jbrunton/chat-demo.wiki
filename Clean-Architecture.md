This app applies [clean architecture](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html) principles to organise code, in order to ensure the codebase is easy to reason about, test and change.

There are a few key tools and principles of note.

## Application tiers

As per a typical clean architecture, the API code is organised into tiers applying the dependency rule, that is: source code dependencies can only point inwards. The API is divided into the following tiers:

1. Entities (the innermost tier defining types and data repositories).
2. Use cases (the domain logic).
3. Data (serialization and deserialization to a DynamoDB database).
4. The application itself.

## Implementation

A few notes regarding the specifics in this codebase:

1. The dependency rule is enforced by [eslint-plugin-boundaries](https://github.com/javierbrea/eslint-plugin-boundaries). See the [.eslintrc.js](https://github.com/jbrunton/chat-demo/blob/main/services/api/.eslintrc.js) config file for how these are defined.
2. Data access is confined to the `data` module. None of the other modules (the `app` module – where web controllers are defined – included) can directly depend on this. This ensures the entire application – controllers and all – are unit testable without a heavyweight dependenciy on a database. (This is facilitated with in-memory data repository implementations which are tested with the same tests as the production DynamoDB repositories. See [dynamodb.messages.repository.e2e-spec.ts](https://github.com/jbrunton/chat-demo/blob/main/services/api/src/data/repositories/dynamodb.messages.repository.e2e-spec.ts) for an example.) 