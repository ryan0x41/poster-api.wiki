
---
### User Authentication and Actions

#### Register a User

**Endpoint:** `POST /user/register` 

**Request Body:** 

> **note:** passwords must contain **one uppercase letter, one lowercase letter, one digit and one special character**, emails are also validated

Example password: `Hello@123`

```json
{ 
	"username": "exampleUser", 
	"email": "example@example.com", 
	"password": "Hello@123"
}
```

**Response:**

```json
{
    "message": "user created successfully",
    "user": {
        "id": "user-id-here",
        "username": "exampleUser",
        "email": "example@example.com"
    }
}
```

---
#### Login User

**Endpoint:** `POST /user/login`

**Request Body:** 

```json
{ 
	"usernameOrEmail": "exampleUser", 
	"password": "Hello@123"
}
```

*or using email*

```json
{ 
	"usernameOrEmail": "example@example.com", 
	"password": "Hello@123"
}
```

**Response:**

```json
{
    "message": "user created successfully",
    "user": {
        "id": "user-id-here",
        "username": "exampleUser",
        "email": "example@example.com"
    }
}
```

---
#### Get User Profile

**Endpoint:** `GET /user/profile/:username`

**Example:**

```http
GET /user/profile/0xryan
```

**Response:**

```json
{
  "message": "retrieved user successfully",
  "user": {
    "id": "user-id-here",
    "username": "exampleUser",
    "email": "example@example.com",
    "profileImageUrl": "https://res.cloudinary.com/image.jpg",
    "accountCreation": 1738198517933
  }
}
```

---
#### Update User Info

**Endpoint:** `POST /user/update-info`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Request Body:**

```json
{
	"newEmail": "example@example.com",
	"newUsername": "exampleUser"
}
```

**Response:**

> since the website holds information like **username** and **email** within the `authToken` itself, we need to update the `authToken` when we make a change to either the **username** and or **email**

```json
{
	"message": "updated info successfully",
	"token": "some-auth-token"
}
```

---
#### Delete Account

**Endpoint:** `POST /user/delete-account 

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Request Body:** 

```json
{
    "userId": "user-id-here",
    "usernameOrEmail": "exampleUser",
    "password": "examplePassword"
}
```

**Response:**

```json
{
	"message": "goodbye exampleUser ;("
}
```

---

#### Update Profile Picture

**Endpoint:** `POST /user/profile-image`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: multipart/form-data
```

**Request Body:**

```
image=@/path/to/image.jpg
```

**Response:**

```json
{
	"message": "image uploaded successfully",
	"userId": "user-id-here",
	"imageUrl": "https://cloudinary.com/image.jpg"
}
```

---
### Posts

#### Create a Post 

**Endpoint:** `POST /post/create`

**Headers:**

```
Content-Type: application/json
Cookie: authToken=your-auth-token
```

**Request Body:**

> **note:** images can be an array of image url's
> **see:** [[Poster API Documentation#General Purpose Image Uploading]]

```json
{
    "title": "My First Post!",
    "content": "Content of my first post!",
    "images": []
}
```

**Response:**

```json
{
	"message": "post created successfully",
	"id": "post-id"
}
```

---
#### Get Posts by a User

**Endpoint:** `GET /post/author/:userId`

**Example:**

```http
GET /post/author/user-id-here
```

**Response:**

```json
{
  "message": "posts retrieved successfully",
  "posts": [
    {
      "_id": "67a3cbde1e0ffac36eb56df0",
      "postId": "post-id-here",
      "title": "my fourth post!",
      "content": "content of my fourth post!",
      "author": "user-id-here",
      "postDate": "2025-02-05T20:36:46.975Z",
      "likes": 0,
      "likedBy": [],
      "images": []
    }
  ]
}
```

---
### Comments

#### Add Comment to Post

**Endpoint:** `POST /comment/create`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request Body:**

```json
{
    "postId": "post-id-here",
    "content": "First comment :)"
}
```

**Response:**

```json
{
	"message": "comment created successfully",
	"commentId": "new-comment-id-here"
}
```

---
#### Like a Comment

**Endpoint:** `POST /comment/like`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request Body:**

```json
{
    "commentId": "comment-id-here"
}
```

**Response:**

```json
{
	"message": "like added",
	"commentId": "comment-id"
}
```

*or if the user has already liked the post*

```json
{
	"message": "like removed",
	"commentId": "comment-id"
}
```

---
#### General Purpose Image Uploading

> **note:** this is a general endpoint for image uploads, this will currently be used for attaching images to posts, there is a separate endpoint for user account profile picture image uploading

**Endpoint:** `POST /upload/image`

**Headers:**

```
Content-Type: multipart/form-data
Cookie: authToken=your-auth-token
```

**Request Body:**

```
image=@/path/to/image.jpg
```

**Response:**

```json
{
	"message": "image uploaded successfully",
	"imageUrl": "https://cloudinary.com/image.jpg"
}
```

---
### Error handling

> any request that errors an error message will be available in the response, look for the key `error`

**Endpoint:** `ANY`

**Request Body**:

```bash
ANY
```

**Response:**

```json
{
	"error": "error message"
}
```