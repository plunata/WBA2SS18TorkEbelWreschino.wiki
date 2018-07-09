## License and further documentation

We are providing this API so website developers can use our data in new and interesting ways. We allow developers to query our server for information that they can present on their own websites.  

&nbsp;

## Web API Key

We are providing all API data without an API key.

&nbsp;

## Output Formats
Every method returns its results only in JSON format.  

#### JSON
 - The API returns an object containing the named object with the result data.
 - Arrays are represented as an array with the name of the type of the objects it contains (i.e. an object named "items" would contain an array of (several) objects from the same type following the "item" structure).

If you do not specify a format, your results will be returned in JSON format.

&nbsp;

## Resources
All API calls take the form `http://https://wba2ss18.herokuapp.com/{resource name}`.

&nbsp;

### Games/{gameId}
Example URL: `http://https://wba2ss18.herokuapp.com/games/123` (this will return the game information about 'World of Warcraft')

#### Return Value
Returns basic game informations about a certain game.

#### Method
- GET

#### Public Data
- gameID
  - ID of the game
- name
  - name of the game
- rating
  - global rating for this game
- release_dates
  - release dates for a certain game and its DLCs
- cover
  - object that contains information about the image url and the image's width and height

&nbsp;

### Games
Example URL: `http://https://wba2ss18.herokuapp.com/games`

#### Return Value
Returns **list** with information about all games

#### Method
- GET

#### Public Data
- name
  - name of each games
- href
  - link to informations about each game

#### Private Data
- id
  - ID of each game

&nbsp;

### Users
Example URL: `http://https://wba2ss18.herokuapp.com/users`

#### Return Value
Returns **list** containing informations about all users

#### JSON example for users
```JSON
{
	"data": [{
		"id": 1,
		"name": "Name1",
		"nachname": "Nachname1",
		"username": "username1",
		"games": [{
			"name": "Game1",
			"tags": ["tag1", "tag2"]
		}]
	}],
	"lastUserId": 2
}
```

#### Method
- GET

#### Public Data
- name
  - name of each users
- nachname
  - surname of each user
- username
  - user name and display names of each user
- href
  - link to informations about each user
- games
  - list containing all games each user likes
  - every listed game contains name and tags

#### Private Data
- id
  - ID of each user

&nbsp;

### Users/{userId}
Example URL: `http://https://wba2ss18.herokuapp.com/users/1`

#### Return Value
Returns all information about a certain user

#### Method
- GET
- PUT
- POST
- DLETE

#### Public Data
- name
  - name of a certain user
- nachname
  - surname of a certain user
- username
  - user name and display name of the user
- href
  - link to information about the user
- games
  - list of all games a certain user likes
  - every game contains name and tags

#### Private Data
- id
  - ID of a certain user

&nbsp;

### Events
Example URL: `http://https://wba2ss18.herokuapp.com/events`

#### Return Value
Returns **list** of all Information about all events

#### Method
- GET

#### Public Data
- name
  - name of a certain event
- members
  - list of users that are participating in the event
  - only user links are listed
- queue
  - list of users that are about to participate in the event
  - only user links are listed
- href
  - link to information about the event
- game
  - game related to this event
- requirements
  - requirements set for this event
- tags
  - list of all tags related to this event

#### Private Data
- id
  - ID of the event
- members
  - list of users that are participating in this event
  - only user IDs are listed

&nbsp;

### Events/{eventId}
Example URL: `http://https://wba2ss18.herokuapp.com/events/1`

#### Return Value
Returns information about a certain event

#### JSON example for events
```JSON
{
	"data": [{
		"id": "1",
		"name": "Event 1",
                "date": 01.01.2019,
		"members": ["0"],
		"maxMember": "1",
		"game": "Game 1",
		"requirements": "none",
		"tags": ["tag1"]
	}],
	"lastGroupsID": 2
}
```

#### Method
- GET
- PUT
- POST
- DELETE

#### Public Data
- name
  - name of a certain event
- members
  - list of users that are participating in this event
  - only user links are listed
- queue
  - list of users that are about to participate in this event
  - only user links are listed
- href
  - link to information about this event
- game
  - game related to this event
- requirements
  - requirements set for this event
- tags
  - list of all tags related to this event

#### Private Data
- id
  - ID of the event
- members
  - list of users that are participating in this event
  - only user IDs are listed

&nbsp;

### Groups
Example URL: `http://https://wba2ss18.herokuapp.com/groups`

#### Return Value
Returns **list** containing information about all groups

#### JSON example for groups
```JSON
{
	"data": [{
		"id": "1",
		"name": "Gruppe 1",
		"members": ["0"],
		"maxMember": "1",
		"game": "Game 1",
		"requirements": "none",
		"tags": ["tag1"]
	}],
	"lastGroupsID": 2
}
```

#### Method
- GET

#### Public Data
- name
  - name of each group
- members
  - list of users that are participating in each group
  - only user links are listed
- maxMember
  - maximum amount of members in each group
- href
  - link to the information about each group
- game
  - games related to each groups
- requirements
  - requirements set for each group
- tags
  - list of all tags that are related to each group

#### Private Data
- id
  - IDs of the groups
- members
  - list of users that are participating in each group
  - only user IDs are listed

&nbsp;

### Groups/{groupId}
Example URL: `http://https://wba2ss18.herokuapp.com/groups/1`

#### Return Value
Returns the information about a certain group

#### Method
- GET
- PUT
- POST
- DELETE

#### Public Data
- name
  - name of this group
- members
  - list of the users that are participating in the group
  - only the user links are listed
- maxMember
  - maximum amount of members in a group
- href
  - link to information about the group
- game
  - game related to this group
- requirements
  - requirements set for this group
- tags
  - list of all tags that are related to this group

#### Private Data
- id
  - ID of the group
- members
  - list of users participating in this group
  - only the user IDs are listed