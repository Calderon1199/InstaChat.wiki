# The Internets API Document

## User Authentication / Authorization

## All endpoints that require authentication

`All endpoints that require a user to be logged in:`

- Request: Endpoints that require authentication

- Error Response: Require authentication

  - Status Code: `401`

  - Headers:

    - Content-Type: application/json

  - Body:
    ```json
    {
      "message": "Authentication required"
    }
    ```

## All endpoints that require proper authorization

`All endpoints that require authentication and the current user does not have the correct role(s) or permission(s):`

- Request: endpoints that require proper authorization

- Error Response: Require proper authorization

  - Status Code: `403`

  - Headers:

    - Content-Type: application/json

  - Body:
    ```json
    {
      "message": "Forbidden"
    }
    ```

## Log In a User

`Logs in a current user with valid credentials and returns the current user's
information.`

- Require Authentication: False
- Request

  - Method: `POST`
  - URL: `/login`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "credential": "john.smith@gmail.com",
      "password": "secret password"
    }
    ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "id": 1,
    "username": "Demo-lition",
    "profileImg": "example.png",
    "email": "demo@user.io",
    "createdAt": "2024-01-30T06:15:51.759Z",
    "updatedAt": "2024-01-30T06:15:51.759Z"
   }
  ```

`Error Response: Invalid credentials`

- Status Code: `401`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Invalid credentials"
  }
  ```

`Error response: Body validation errors`

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error"),
    "errors": {
      "credential": "Email or username is required",
      "password": "Password is required"
    }
  }
  ```

## Sign Up a User

`Creates a new user, logs them in as the current user, and returns the current
user's information.`

- Require Authentication: False
- Request

  - Method: `POST`
  - URL: `/users`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "email": "john.smith@gmail.com",
      "username": "JohnSmith",
      "password": "Secret"
    }
    ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
   "id": 1,
   "username": "Demo-lition",
   "profileImg": "",
   "email": "demo@user.io",
   "createdAt": "2024-01-30T06:15:51.759Z",
   "updatedAt": "2024-01-30T06:15:51.759Z"
  }
  ```

`Error response: User already exists with the specified email`

- Status Code: `500`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "User already exists",
    "errors": {
      "email": "User with that email already exists"
    }
  }
  ```

`Error response: User already exists with the specified username`

- Status Code: `500`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "User already exists",
    "errors": {
      "username": "User with that username already exists"
    }
  }
  ```

`Error response: Body validation errors`

- Status Code: `400`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Bad Request", // (or "Validation error"),
    "errors": {
      "email": "Invalid email",
      "username": "Username is required",
      "firstName": "First Name is required",
      "lastName": "Last Name is required"
    }
  }
  ```

# Posts

## Get all posts

`Returns all posts.`

- Require Authentication: False

- Request
  - Method: `GET`
  - URL: `/api/posts`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "posts": [
         {
           "id": 2,
           "userId": 2,
           "categoryId": 1,
           "title": "Tech Stack Recommendations: What's Your Go-To Toolkit?",
           "postText": "Discuss and share your preferred tech stack! Whether you're a backend developer, frontend wizard, or full-stack enthusiast, let the community know about your go-to programming languages, frameworks, and tools. Provide insights into why you love your tech stack and how it has enhanced your development workflow.",
           "createdAt": "2024-01-30T06:15:51.923Z",
           "updatedAt": "2024-01-30T06:15:51.923Z",
           "User": {},
           "Group": {},
           "Likes": [],
           "Comments": [],
           "PostImages": []
         },
         {
           "id": 20,
           "userId": 3,
           "categoryId": 3,
           "title": "Favorite Movie Quotes: Share Yours!",
           "postText": "What are your all-time favorite movie quotes? Whether they're inspiring, funny, or thought-provoking, share the lines that have stayed with you. Engage with the community and discover new memorable quotes from the world of film.",
           "createdAt": "2024-01-30T06:15:51.923Z",
           "updatedAt": "2024-01-30T06:15:51.923Z",
           "User": {},
           "Group": {},
           "Likes": [],
           "Comments": [],
           "PostImages": []
          },
      ]
  }
  ```

## Get all Posts created by the Current User

`Returns all the posts created by the currently logged in user.`

- Require Authentication: True

- Request
  - Method: `GET`
  - URL: `/api/posts/user`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "posts": [
         {
           "id": 2,
           "userId": 2,
           "categoryId": 1,
           "title": "Tech Stack Recommendations: What's Your Go-To Toolkit?",
           "postText": "Discuss and share your preferred tech stack! Whether you're a backend developer, frontend wizard, or full-stack enthusiast, let the community know about your go-to programming languages, frameworks, and tools. Provide insights into why you love your tech stack and how it has enhanced your development workflow.",
           "createdAt": "2024-01-30T06:15:51.923Z",
           "updatedAt": "2024-01-30T06:15:51.923Z",
           "User": {},
           "Group": {},
           "Likes": [],
           "Comments": [],
           "PostImages": []
         },
         {
           "id": 20,
           "userId": 3,
           "categoryId": 3,
           "title": "Favorite Movie Quotes: Share Yours!",
           "postText": "What are your all-time favorite movie quotes? Whether they're inspiring, funny, or thought-provoking, share the lines that have stayed with you. Engage with the community and discover new memorable quotes from the world of film.",
           "createdAt": "2024-01-30T06:15:51.923Z",
           "updatedAt": "2024-01-30T06:15:51.923Z",
           "User": {},
           "Group": {},
           "Likes": [],
           "Comments": [],
           "PostImages": []
          },
      ]
  }
  ```

`Successful Response: No products created`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:
  ```json
  {
    "message": "You have not created any items."
  }
  ```


## Get details of a Product by id

`Returns the details of a post by its id.`

- Require Authentication: False

- Request
  - Method: `GET`
  - URL: `/api/posts/<int:post_id>`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:

  - Content-Type: application/json

- Body:

  ```json
    {
        "id": 2,
        "userId": 2,
        "categoryId": 1,
        "title": "Tech Stack Recommendations: What's Your Go-To Toolkit?",
        "postText": "Discuss and share your preferred tech stack! Whether you're a backend developer, frontend wizard, or full-stack enthusiast, let the community know about your go-to programming languages, frameworks, and tools. Provide insights into why you love your tech stack and how it has enhanced your development workflow.",
        "createdAt": "2024-01-30T06:15:51.923Z",
        "updatedAt": "2024-01-30T06:15:51.923Z",
        "User": {...},
        "Group": {...},
        "Comments": [...{}],
        "PostImages": [...{}]
    }
  ```

  `Error Response: Couldn't find a post with the specified id.`

  - Status Code: `404`

  - Header:

    - Content-Type: application/json

  - Body:
    ```json
    {
      "message": "Post couldn't be found"
    }
    ```

## Create a Post

`Creates and returns a new Post.`

- Require Authentication: True

- Request
  - Method: `POST`
  - URL: `/api/posts/submit`
  - Body:
    ```json
    {
      "title": "What I've learned from using react.js",
      "postText": "It's an incredibly powerful technology.",
      "categoryId": 3,
    }
    ```

`Successful Response`

- Status Code: `201`
- Headers:

  - Content-Type: application/json

- Body:

  ```json
  {
    "categoryId": 3,
    "createdAt": "2024-02-05T07:25:56.003Z",
    "id": 93,
    "postText": "This is a new post",
    "title": "New Post",
    "updatedAt":"2024-02-05T07:25:56.003Z",
    "userId": 1
  }
  ```

  `Error Response: Body validation error`

  - Status Code: `400`
  - Header:

    - Content-Type: application/json

  - Body:
    ```json
    {
    "message": "Bad Request", // (or "Validation error"),
    "errors": {
    "title": "Please provide a title.",
    "postText": "Post text cannot start or end with a space.",
    "categoryId": "Please provide a category.",
    "url": "Preview image is required" or "Preview image must be .jpg, .jpeg or .png format."
      }
    }
    ```

## Edit a Post

`Updates and returns an existing Post.`

- Require Authentication: True
- Require proper authorization: Post must belong to the current user
- Request

  - Method: `PUT`
  - URL: `/api/posts/<int:postId>`
  - Headers:
    - Content-Type: application/json
  - Body:

    ```json
    {
      "postText": "I'm updating this post description."
    }
    ```

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "Comments":[],
    "Group":{"name": "Film"},
    "PostImages":[],
    "User":{"username": "Demo-lition", "profileImg": "example.png"},
    "categoryId":3,
    "createdAt":"2024-02-05T07:25:56.003Z",
    "id":93,
    "postText":"I'm updating this post description.",
    "title":"Top 10 Gadgets of 2023",
    "updatedAt":"2024-02-05T07:49:45.907Z",
    "userId":1
  }
  ```

`Error response: Couldn't find a post with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Post not found"
  }
  ```

## Delete a Post

`Deletes an existing Post.`

- Require Authentication: True

- Require proper authorization: Post must belong to the current user
- Request
  - Method: `DELETE`
  - URL: `/api/post/<int:postId>`
  - Body: none

`Successful Response`

- Status Code: `200`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Successfully deleted"
  }
  ```

`Error response: Couldn't find a Post with the specified id`

- Status Code: `404`
- Headers:
  - Content-Type: application/json
- Body:

  ```json
  {
    "message": "Post couldn't be found"
  }
  ```