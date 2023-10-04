## Base URL Endpoint
- Trivia API: [https://the-trivia-api.com/docs/v2/#tag/Questions](https://the-trivia-api.com/docs/v2/#tag/Questions)
- https://the-trivia-api.com/v2/questions
- Calling this will return a default of 10 random questions with random categories and difficulties

## Query

- Anytime you follow an endpoint with `?` it will let the API know you want specific data
- Example:
  `https://the-trivia-api.com/v2/questions?categories=music`
- The example will now return 10 questions about music but the difficulties will be random
- If you want to chain queries you add a `&` after every query
- Example:
  `https://the-trivia-api.com/v2/questions?categories=music&difficulties=easy`
- The example will return 10 questions about music with easy difficulties
- If you look at the documentation in the base URL endpoint section under "Get a random set of questions" you can see all the queries you can make