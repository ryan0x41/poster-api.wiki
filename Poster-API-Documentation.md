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

**Response Body:**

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

**Response Body:**

```json
{
    "message": "user created successfully",
    "token": "some-auth-token"
}
```

---
#### Get User Profile

**Endpoint:** `GET /user/profile/:username`

**Example:**

```http
GET /user/profile/0xryan
```

**Response Body:**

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

**Response Body:**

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

**Response Body:**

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

**Response Body:**

```json
{
	"message": "image uploaded successfully",
	"userId": "user-id-here",
	"imageUrl": "https://cloudinary.com/image.jpg"
}
```

---
#### Follow/Unfollow a User

**Endpoint:** `POST /user/follow`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request Body:**

```json
{
	"userIdToFollow": "user-id-here"
}
```

**Response Body:**

```json
{
    "message": "user followed successfully"
}
```

*or if the user has followed already*

```json
{
    "message": "user unfollowed successfully"
}
```

---
#### Get Home Feed

**Endpoint:** `GET /user/feed/:page`

**Headers**:

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Example:**

```http
GET /user/feed/:page
```

**Response Body:**

```json
{
    "message": "user feed retrieved successfully",
    "posts": [
        {
            "postId": "some-post-id",
            "title": "this is a post title",
            "content": "content content content",
            "author": "some-user-id",
            "postDate": "2025-02-10T23:57:55.948Z",
            "likes": 0,
            "likedBy": [],
            "images": []
        }
    ],
    "page": 1
}
```

---
#### Get Following

**Endpoint:** `GET /user/following/:userId`

**Example:**

```http
GET /user/following/:userId
```

**Response Body:**

```json
{
  "message": "user following retrieved successfully",
  "following": [
    {
      "id": "some-user-id",
      "username": "exampleUsername",
      "accountCreation": 1739228095422
    }
  ]
}
```

---
#### Get Followers

**Endpoint:** `GET /user/followers/:userId`

**Example:**

```http
GET /user/followers/:userId
```

**Response Body:**

```json
{
  "message": "user followers retrieved successfully",
  "followers": [
    {
      "id": "some-user-id",
      "username": "exampleUsername",
      "accountCreation": 1739032110944,
      "profileImageUrl": "https://res.cloudinary.com/something.jpg"
    }
  ]
}
```

---



### Notifications

> notifications are created automatically for the following user actions, **follow, message and comment**, each of these are associated with a `recipientId` the one who receives the notification
#### Get Notification

**Endpoint:** `GET /notification/:notificationId`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
GET /notification/:notificationId
```

**Response Body:**

```json
{
    "message": "notification recieved successfully",
    "notification": {
        "created": "2025-02-18T21:05:09.448Z",
        "notificationId": "some-notification-id",
        "recipientId": "some-user-id",
        "notificationMessage": "exampleUser commented on your post.",
        "contentRedirect": 0,
        "read": false
    }
}
```

#### Get Notification Feed

**Endpoint:** `GET /notification/all/:pageNumber?`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
GET /notification/all/:pageNumber?
```

**Response Body:**

```json
{
    "message": "notifications recieved successfully",
    "page": 1,
    "totalPages": 1,
    "totalNotifications": 1,
    "notifications": [
        {
            "created": "2025-02-18T21:05:09.448Z",
            "notificationId": "some-notification-id",
            "recipientId": "some-user-id",
            "notificationMessage": "exampleUser commented on your post.",
            "contentRedirect": 0,
            "read": false
        }
    ]
}
```

#### Read Notification

**Endpoint:** `PATCH /notification/read/:notificationId`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
PATCH /notification/read/:notificationId
```

**Response Body:**

> the `read` key in the notification will now be set to `true`

```json
{
    "message": "read receipt sent successfully"
}
```

#### Delete Notification

> once notifications have been read and have been lingering for some time, we can delete them

**Endpoint:** `PATCH /notification/delete/:notificationId`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
PATCH /notification/delete/:notificationId
```

**Response Body:**

```json
{
	"message": "deleted notification successfully"
}
```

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

**Response Body:**

```json
{
    "message": "post created successfully",
    "postId": "created-post-id"
}
```

---
#### Delete a Post

**Endpoint:** `DELETE /post/delete/:postId`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
DELETE /post/delete/:postId
```

**Response Body:**

```json
{
	"message": "success"
}
```

---
#### Get Posts by a User

**Endpoint:** `GET /post/author/:userId`

**Example:**

```http
GET /post/author/:userId
```

**Response Body:**

```json
{
  "message": "posts retrieved successfully",
  "posts": [
    {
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
#### Get Post By ID

**Endpoint:** `GET /post/:postId`

**Example**:

```http
GET /post/:postId
```

**Response Body:**

```json
{
  "message": "success",
  "post": {
    "postId": "88eccb23-803b-40b8-af4d-03da3680c576",
    "title": "title",
    "content": "something",
    "author": "c4927223-6990-4200-ba84-6b525d007263",
    "postDate": "2025-02-08T16:29:23.386Z",
    "likes": 0,
    "likedBy": [],
    "images": [],
    "comments": []
  }
}
```

---
#### Search Post By Query

> **note:** the query supports regular expressions, and the query can be either the post title or content, the search is case-insensitive

**Endpoint:** `POST /post/search`

**Headers:**

```bash
Content-Type: application/json
```

**Request Body:**

```json
{
	"searchQuery": "post title or some content"
}
```

**Response Body:**

```json
{
  "message": "posts found",
  "posts": [
    {
      "postId": "post-id-here",
      "title": "title",
      "authorId": "user-id-here"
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

**Response Body:**

```json
{
	"message": "comment created successfully",
	"commentId": "new-comment-id-here"
}
```

---
#### Delete a Comment

**Endpoint:** `DELETE /commment/delete/:commentId`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
DELETE /comment/delete/:postId
```

**Response Body:**

```json
{
	"message": "success"
}
```

---
#### Get Comment By ID

**Endpoint:** `GET /comment/:commentId`

**Example:**

```http
GET /comment/:commentId
```

**Response Body:**

```json
{
  "message": "comment retrieved successfully",
  "comment": {
    "author": "some-user-id",
    "content": "some comment content",
    "postId": "some-post-id",
    "likes": 0,
    "likedBy": []
  }
}
```

---
#### Get Comments by Post ID

**Endpoint:** `GET /comment/post/:postId`

**Example:**

```http
GET /comment/post/:postId
```

**Response Body:**

```json
{
  "message": "comments retrieved successfully",
  "comments": [
    {
      "commentId": "some-comment-id",
      "author": "some-user-id",
      "content": "hi, i really like this post, great work",
      "postId": "some-post-id",
      "likes": 1,
      "likedBy": [
        "some-user-id"
      ]
    },
    {
      "commentId": "some-comment-id",
      "author": "some-user-id",
      "content": "something something something",
      "postId": "some-post-id",
      "likes": 0,
      "likedBy": []
    }
  ]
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

**Response Body:**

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
### Messaging and Conversations

#### Start a Conversation

**Endpoint:** `POST /conversation/create`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request Body:**

> **note:** you do not need to add yourself to the participants list if you are creating the conversation

```json
{
	"participants": [
		"some-user-id-here",
		"another-user-id-here"
	]
}
```

**Response Body:**

```json
{
	"message": "conversation started successfully",
	"conversationId": "1e4ad0f6-3990-4537-b701-0a07b1ed4e71"
}
```

---
#### Send a Message 

**Endpoint:** `POST /message/send`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request Body:**

```json
{
	"conversationId": "some-conversation-id",
	"content": "hello world!"
}
```

**Response Body:**

```json
{
	"message": "message sent successfully"
}
```

---
#### Get All Conversation Information

**Endpoint:** `GET /conversation/all`

**Headers**:

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
GET /conversation/all
```

**Response Body:**

```json
{
  "message": "conversations retrieved successfully",
  "conversations": [
    {
      "conversationId": "some-conversation-id",
      "participants": [
        "some-user-id",
        "another-user-id"
      ],
      "createdAt": "2025-02-12T17:31:43.158Z"
    }
  ]
}
```

---
#### Get a Conversation Message Thread

**Endpoint:** `GET /message/thread/:conversationId`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
GET /message/thread/:conversationId
```

**Response Body:**

```json
{
  "message": "message thread recieved",
  "messages": [
    {
      "sender": "some-user-id",
      "content": "hello guys",
      "sendAt": "2025-02-12T17:59:37.784Z"
    },
    {
      "sender": "some-user-id",
      "content": "this is some message content",
      "sendAt": "2025-02-12T17:59:42.426Z"
    },
    {
      "sender": "some-user-id",
      "content": "hello again",
      "sendAt": "2025-02-12T19:19:54.968Z"
    },
    {
      "sender": "some-user-id",
      "content": "running out of things to say",
      "sendAt": "2025-02-12T19:20:21.117Z"
    }
  ]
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

**Response Body:**

```json
{
	"message": "image uploaded successfully",
	"imageUrl": "https://cloudinary.com/image.jpg"
}
```

---
### Spotify

> **please note that all JSON responses in this section will be simplified for my own sanity, songs may contain multiple artists, songs/artists/albums will all have a url attached along with an album image**
#### Link Account

**Endpoint:** `GET /spotify/auth`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Example:**

```http
GET /spotify/auth
```

**Response Body:**

> the user on whatever application, whether that be a front-end web app or mobile application, will have to be redirected to `authorizeURL` to link Spotify they will then be redirected to the call back url

```json
{
  "message": "success",
  "authorizeURL": "https://accounts.spotify.com/authorize..."
}
```

---
##### Callback

**Endpoint:** `GET /spotify/callback?code=:code&state=:state`

**Example:**

```http
GET /spotify/callback?code=:code&state=:state
```

**Response Body:**

```json
{
	"message": "spotify connected successfully"
}
```

---
#### Top Artists `AND OR` Tracks

> this endpoint allows us to retrieve the current logged in users or any user who has a Spotify account linked, top artists, top tracks or both

> note that if `userId` is never provided in the request, it will default to `req.user.id` from the `authToken` (the person who requests the data)

---
##### Artists

**Endpoint:** `GET /spotify/top/artists/:userId?`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Example:**

```http
GET /spotify/top/artists/:userId?
```

**Response Body:**

```json
{
  "artists": [
    {
      "id": "artist_123",
      "name": "Aquatrax",
      "genres": ["dub techno"],
      "followers": 196,
      "popularity": 1
    },
    {
      "id": "artist_456",
      "name": "Rhythm & Sound",
      "genres": ["dub techno", "dub"],
      "followers": 41286,
      "popularity": 33
    }
  ]
}
```

---
##### Tracks

**Endpoint:** `GET /spotify/top/tracks/:userId?`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Example:**

```http
GET /spotify/top/tracks/:userId?
```

**Response Body:**

```json
{
  "tracks": [
    {
      "id": "track_123",
      "name": "Naga",
      "album": "Nin92wo 10 Years",
      "artist": "Masseran",
      "played_at": "2025-02-20T23:27:56Z"
    },
    {
      "id": "track_456",
      "name": "XX 12 B2",
      "album": "XX 12",
      "artist": "Decoder",
      "played_at": "2025-02-20T23:22:15Z"
    }
  ]
}

```

---
##### Both

**Endpoint:** `GET /spotify/top/:userId?`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Example:**

```http
GET /spotify/top/:userId?
```

**Response Body:**

```json
{
  "artists": [
    {
      "id": "artist_123",
      "name": "Aquatrax",
      "genres": ["dub techno"],
      "followers": 196,
      "popularity": 1
    },
    {
      "id": "artist_456",
      "name": "Rhythm & Sound",
      "genres": ["dub techno", "dub"],
      "followers": 41286,
      "popularity": 33
    }
  ],
  "tracks": [
    {
      "id": "track_123",
      "name": "Massive Gong",
      "album": "Collective Perception",
      "artist": "Cratan",
      "played_at": "2025-02-20T23:27:56Z"
    },
    {
      "id": "track_456",
      "name": "XX 12 B2",
      "album": "XX 12",
      "artist": "Decoder",
      "played_at": "2025-02-20T23:22:15Z"
    }
  ]
}
```

---
#### Currently Playing

> as before if no `userId` is provided it defaults to self

**Endpoint:** `GET /spotify/playing/:userId?`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Example:**

```http
GET /spotify/playing/:userId?
```

**Response Body:**

```json
{
  "tracks": [
    {
      "played_at": 1740094953245,
      "track": {
        "id": "track_123",
        "name": "Uncertain Destiny",
        "album": "Looking For Balance",
        "artists": "Dani Durán (ES)"
      }
    }
  ]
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

**Response Body:**

```json
{
	"error": "error message"
}
```

---
### Reporting and Report handling

> a report can be made by **any** user, but only users with the `isAdmin` flag set as `true` can handle reports
#### Create a report

**Endpoint:** `POST /report/create`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request:**

```json
{
	"type": "post",
	"idToReport": "post-id",
	"userMessage": "i dont like this post!"
}
```

*or*

```json
{
	"type": "comment",
	"idToReport": "comment-id",
	"userMessage": "i dont like this comment!"
}
```

**Response Body:**

```json
{
    "message": "report created successfully",
    "reportId": "some-report-id"
}
```

---
#### Get all Reports

**Endpoint:** `GET /report/all/:pageNumber?`

**Headers:**

```
Cookie: authToken=your-auth-token
```

**Example:**

```http
GET /reports/all/1
```

**Response Body:**

```json
{
  "message": "reports fetched successfully",
  "reports": {
    "page": 1,
    "totalPages": 1,
    "totalReports": 1,
    "reports": [
      {
        "reportId": "some-report-id",
        "idToReport": "some-content-id", // yeah change this to contentId
        "type": "post", // post or comment
        "userMessage": "i dont like this post!",
        "reportedBy": "some-user-id"
      }
    ]
  }
}
```

---
#### Process Report

> when processing a report you should have `action` key, there are 4 types of actions

1. **dismiss** - delete report, dont do anything
2. **ban** - ban user that was reported, delete report
3. **warn** - add a warning to the user who reported, delete content
4. **delete** - delete content associated with report, delete report

**Endpoint:** `POST /report/process`

**Headers:**

```
Cookie: authToken=your-auth-token
Content-Type: application/json
```

**Request:**

```json
{
	"reportId": "some-report-id",
	"action": "ban" // - dismiss, warn or delete
}
```

**Response Body:**

```json
{
	"message": "user banned successfully"
}
```

---