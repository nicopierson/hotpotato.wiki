# API-Routes

**Goal**: _Choose a couple of API Routes to implement._

To make a REST API request you may combine a URL with an HTTP method `GET`, `POST`, `PUT`, or `DELETE`. Logged in users may only `POST`, `PUT`, `DELETE` owned Lists and Tasks, which are dynamically rendered AJAX requests. Any verification will be validated with session authentication.

## Definite routes we will implement
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/recipes` | `POST` | create a new list |
| `/api/recipes/:id` | `PUT` | edit the list with the id |
| `/api/recipes/:id` | `DELETE` | delete the list with the id |
| `/api/recipes/:id/tasks` | `POST` | create a new task belonging to a list |

## Routes for future reference

| Resources |
| -------- |
| 1. [Lists](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#lists) |
| 2. [Tasks](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#tasks) |
| 3. [Tags](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#tags) |
| 4. [Users](https://github.com/TheGuilbotine/TheIdealess/wiki/API-Documentation#users) |

## Recipes
A logged in user can `GET` any Recipes available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/recipes` | `GET` | request all list collections |
| `/api/users/:id/recipes` | `GET` | request all list collections owned by a specific user|
| `/api/recipes/:id` | `GET` | request a single list by the id number |

A logged in user can `POST`, `PUT`, or `DELETE` only Lists owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/recipes` | `POST` | create a new list |
| `/api/recipes/:id` | `PUT` | edit the list with the id |
| `/api/recipes/:id` | `DELETE` | delete the list with the id |

## Reviews
A logged in user can `GET` any Reviews available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/reviews` | `GET` | request all reviews |
| `/api/recipes/:id/reviews` | `GET` | request all reviews in a recipe |
| `/api/users/:id/reviews` | `GET` | request all review collections owned by a specific user|

A logged in user can `POST`, `PUT`, or `DELETE` only Lists owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/recipes/:id/reviews` | `POST` | create a new reviews belonging to a recipe |
| `/api/reviews/:id` | `PUT` | edit the review by the id |
| `/api/reviews/:id` | `DELETE` | delete the review with the id |

## Tags
A logged in user can `GET` any Lists available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/tags` | `GET` | request all tag collections |
| `/api/recipes/:id/tags` | `GET` | request all tags in a recipe |
| `/api/users/:id/tags` | `GET` | request all tag collections labeled by a specific user|
| `/api/tags/:id/recipes` | `GET` | request all lists by a tag id |

A logged in user can `POST`, `PUT`, or `DELETE` only Lists owned by the same user:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/tags` | `POST` | create a new tag |
| `/api/recipes/:id/tags` | `POST` | create a new tag belonging to a recipe |
| `/api/tags/:id` | `PUT` | edit the tag by the id |
| `/api/tags/:id` | `DELETE` | delete the tag by the id |


# Reference for later

## Users
A logged in user can `GET` any Lists available in the database:
| Path | HTTP Verb | Description |
| ---- | --------- | ----------- |
| `/api/users` | `GET` | request all user collections |
| `/api/users/:id` | `GET` | request a specific user |

A logged in user cannot `POST`, `PUT`, or `DELETE`.