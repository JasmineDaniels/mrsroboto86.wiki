# API Data Types

### CredentialsDto
``` javascript
{
  username: string,
  password: string
}
```

### ProfileDto
``` javascript
{
  firstname: string,
  lastname: string,
  email:string,
  phone: string
}
```

### BasicUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  admin: boolean,
  active: boolean,
  status: string
}
```

### FullUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  admin: boolean,
  active: boolean,
  status: string,
  companies: [CompanyDto],
  teams: [TeamDto]
}
```

### UserRequestDto
``` javascript
{
  credentials: CredentialsDto,
  profile: ProfileDto,
  admin: boolean,
}
```

### TeamDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  users: [BasicUserDto]
}
```

### CompanyDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  teams: [TeamDto],
  users: [BasicUserDto]
}
```

### AnnouncementDto
``` javascript
{
  id: long,
  date: timestamp,
  title: string,
  message: string,
  author: BasicUserDto
}
```

### ProjectDto
``` javascript
{
  id: long,
  name: string,
  description: string,
  active: boolean,
  team: TeamDto
}
```

### AnnouncementRequestDto
``` javascript
{
  title: string,
  message: string,
  author: BasicUserDto
}
```

---

# API Endpoints

### `POST /users/login`
Logs a user into the application. If any required fields are missing or the `credentials` passed in do not match those of an active user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `GET company/{id}/users`
Retrieves a list of all active users that work for the given company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['FullUserDto']
```

### `POST company/{id}/users`
Posts a new user for the provided company. If user already exists, an error should be sent in lieu of a response.

#### Request
``` javascript
'UserRequestDto'
```

#### Response
``` javascript
'BasicUserDto'
```

### `DELETE company/{id}/users/{userId}/delete`
Sets the user as inactive and not seen when getting all users. If user is not found, an error is sent.

#### Response
``` javascript
200 OK on success, 400 Not Found failure
```

### `GET company/{id}/announcements`
Retrieves a list of all non-deleted announcements for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['AnnouncementDto']
```

### `GET company/{id}/teams`
Retrieves a list of all non-deleted teams for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['TeamDto']
```

### `GET company/{id}/teams/{id}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectDto']
```

### `GET announcements/{id}`
Retrieves a single announcement for the provided announcement id. If the announcement id doesn't match an non-deleted announcement, an error should be sent in lieu of a response.

#### Response
``` javascript
'AnnouncementDTO'
```

### `POST company/{id}/announcements`
Posts an announcement. If the company id doesn't exist or is deleted, or the posting user is not an admin, an error should be sent in lieu of a response.

#### Request
``` javascript
'AnnouncementDTO'
```

#### Response
``` javascript
'AnnouncementDTO'
```

### `DELETE annoucements/{id}`
Deletes an announcement with the given id. If the id doesn't exist or is delete, an error should be sent in lieu of a response.

#### Response
``` javascript
'AnnouncementDTO'
``` 

### `GET company/{id}/teams`
Retreives a list of all non-deleted teams of specified company. If there is no team to display in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'CompanyDto'
```

#### Response
``` javascript
'TeamDto'
```

### `GET /team/user/{id}`
Retreive teams of specified user based on its user_id. If user doesn't have a team, an error should be sent in lieu of a response.

#### Request
``` javascript
'UserRequestDto'
```

#### Response
``` javascript
'TeamDto'
```
### `GET /team/{teamId}`
Retrieves team based on provided team_id. If no team found, an error should be sent in lieu of a response.

#### Response
``` javascript
'TeamDto'
```

### `POST /team/{authorId}/company/{companyId}`
Enables admin to create a new team. If team already exists, an error should be sent in lieu of a response.

#### Request
``` javascript
'TeamDto'
```

#### Response
``` javascript
'TeamDto'
```

### `DELETE /team/{teamId}`
Deletes a team with the given id. If the team doesn't exist, an error should be sent in lieu of a response.

#### Response
``` javascript
'Teamdto' with deleted flag set to true.
```

### `GET /projects`
Retrieves a list of all non-deleted projects.

#### Response
``` javascript
['ProjectDto']
```

### `GET /projects/{projectId}`
Retrieves a project. If the given project id does not exist, an error message should be sent in lieu of a response.

#### Response
``` javascript
'ProjectDto'
```

### `GET company/{id}/teams/{id}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectDto']
```

### `PATCH /projects/{projectId}`
Enables users to update the name, description, and active state of a Project. If the project id does not exist, an error message should be sent in lieu of a response.

#### Request
``` javascript
'ProjectDTO'
```

#### Response
``` javascript
'ProjectDTO'
```

### `POST /projects`
Enables admin to create a new project. If the team id provided does not match an active team in the database or given user is not an admin, an error should be sent in lieu of a response.

#### Request
``` javascript
{
  "project": 'ProjectDto',
  "user": 'BasicUserDto'
}
```

#### Response
``` javascript
'ProjectDTO'
```

### `DELETE /projects/{projectId}`
Soft deletes a project with the given id. If the project doesn't exist, an error should be sent in lieu of a response.

#### Response
``` javascript
200 OK on success, 404 Not Found on failure
```
