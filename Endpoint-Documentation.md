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
  email: string,
  phone: string
}
```

### BasicUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
  active: boolean,
  status: string
}
```

### FullUserDto
``` javascript
{
  id: long,
  profile: ProfileDto,
  isAdmin: boolean,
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
  isAdmin: boolean,
}
```

### UserUpdateRequestDto
``` javascript
{
  profile: ProfileDto,
  credentials: CredentialsDto,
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

### TeamRequestDto
``` javascript
{
  name: string,
  description: string,
  teammateIds: [long]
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

### AnnouncementRequestDto
``` javascript
{
  title: string,
  message: string,
  credentials: CredentialsDto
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

### ProjectRequestDto
``` javascript
{
  name: string,
  description: string,
  active: Boolean,
  teamId: Long
}
```

---

# API Endpoints

### `PUT /announcements/{announcementId}`
Update an existing announcement. If any required fields are missing or the `credentials` passed in do not match those of an active/admin user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'AnnouncementRequestDto'
```

#### Response
``` javascript
'AnnouncementDto'
```

### `DELETE /announcements/{announcementId}`
Hard deletes an announcement. If invalid announcementId or the `credentials` passed in do not match those of an active/admin user in the database, an error should be sent in lieu of a response.

#### Request
``` javascript
'CredentialsDto'
```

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

### `GET company/{companyId}/users`
Retrieves a list of all active users that work for the given company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['FullUserDto']
```

### `POST company/{companyId}/user`
Adds new user as employee under given company id. If the user does not exist, it will be created. If the company id provided does not match an active company in the database, any required fields are missing, or the `credentials` passed in do not match that of an active/authorized user, an error should be sent in lieu of a response.

#### Request
``` javascript
'UserRequestDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `GET company/{companyId}/announcements`
Retrieves a list of all non-deleted announcements for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['AnnouncementDto']
```

### `POST company/{companyId}/announcements`
Creates a new announcement under given company id. If the company id provided does not match an active company in the database, any required fields are missing, or the `credentials` passed in do not match that of an active/authorized user, an error should be sent in lieu of a response.

#### Request
``` javascript
'AnnouncementRequestDto'
```

#### Response
``` javascript
'AnnouncementDto'
```

### `GET company/{companyId}/teams`
Retrieves a list of all non-deleted teams for the provided company. If the company id provided does not match an active company in the database, an error should be sent in lieu of a response.

#### Response
``` javascript
['TeamDto']
```

### `POST company/{companyId}/teams`
Creates a new team under given company id. If the company id provided does not match an active company in the database, any required fields are missing, or any given userIds are invalid/inactive, an error should be sent in lieu of a response.

#### Request
``` javascript
'TeamRequestDto'
```

#### Response
``` javascript
'TeamDto'
```

### `PATCH company/{companyId}/teams/{teamId}`
Updates an existing team under given company id. If the company id or team id provided does not match in the database, any required fields are missing, an error should be sent in lieu of a response.

#### Request
``` javascript
'TeamRequestDto'
```

#### Response
``` javascript
'TeamDto'
```

### `DELETE company/{companyId}/teams/{teamId}`
Hard deletes an existing team. If the company id or team id provided does not match in the database, an error should be sent in lieu of a response.

### `GET company/{companyId}/teams/{teamId}/projects`
Retrieves a list of all non-deleted projects for the provided company's team. If the company id or team id provided do not match an active company or team in the database, respectively, an error should be sent in lieu of a response.

#### Response
``` javascript
['ProjectDto']
```

### `POST projects/`
Creates a new project. If team id is missing or does not exist, an error should be sent in lieu of a response.

#### Request
``` javascript
'ProjectRequestDto'
```

#### Response
``` javascript
'ProjectDto'
```

### `PATCH projects/{projectId}`
Updates an existing project. If project id is missing or does not exist, an error should be sent in lieu of a response. If updating team for existing project, team id must exist or an error should be send in lieu of a response.

#### Request
``` javascript
'ProjectRequestDto'
```

#### Response
``` javascript
'ProjectDto'
```

### `DELETE /projects/{projectId}`
Hard deletes a project.

### `PATCH users/{userId}`
Updates an existing user's profile/credentials. If `profile` and `credentials` are both missing, an error should be sent in lieu of a response.

#### Request
``` javascript
'UserUpdateRequestDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `PATCH users/{userId}/reinstate`
Reinstates a user if they've been deleted. If `credentials` is missing or unauthorized, an error should be sent in lieu of a response.

#### Request
``` javascript
'CredentialsDto'
```

#### Response
``` javascript
'FullUserDto'
```

### `DELETE users/{userId}`
Soft deletes a user by setting active to `false`. If the user id provided does not match in the database, an error should be sent in lieu of a response.

### `DELETE /users/{userId}/permanent`
Hard deletes a user (removes from companies/teams)