## License and further documentation

We are providing this API, so website developers can use data from us in new and interesting ways. We are allowing developers to query our Server for information that they can present on their own sites.  


&nbsp;

## Web API Key

We are proving all Data of our API without any API Key.


&nbsp;

## Output Formats
Every method can return its results in only 1 format: JSON.  

#### JSON
 - The API returns an object containing the named object with the result data.
 - Arrays are represented as an array with the name of the type of the objects in the array (ie. an object named "items" containing an array of objects of type "item" would be represented as an object named "items" containing an array named "item" containing several objects following the "item" structure).

If you do not specify a format, your results will be returns in the JSON format.


&nbsp;

## Resources
All API calls take the form "http://api.[placeholder].com/{resource name}".


&nbsp;

### Games/{gameId}
Example URL: http://api.[placeholder].com/games/123 (this will return the game information about 'World of Warcraft')

#### Return Value

Returns basic game information for a Game

#### Method
- GET

#### Public Data
- gameId
  - Id of the game
- name
  - Name of the game
- rating
  - the global rating for this game
- release_dates
  - the release dates for the game and the dlc's
- cover
  - Object with information to the url of the image and the width and hight


&nbsp;

### Games
Example URL: http://api.[placeholder].com/games

#### Return Value
Returns **list** of few information about all games

#### Method
- GET

#### Public Data
- name
  - name of the game
- href
  - link to all informaton of the game

#### Private Data
- id
  - id of the game


&nbsp;

### Users
Example URL: http://api.[placeholder].com/users

#### Return Value
Returns **list** of all Information about all users

#### Method
- GET

#### Public Data
- name
  - name of the user
- nachname
  - the surname of the user
- username
  - user name and display name if the user
- href
  - the link to the information of the user
- games
  - a list with all games the user likes
  - game contains name and tags

#### Private Data
- id
  - id of the user


&nbsp;

### Users/{userId}
Example URL: http://api.[placeholder].com/users/1

#### Return Value
Returns all information of this user

#### Method
- GET
- PUT
- POST
- DLETE

#### Public Data
- name
  - name of the user
- nachname
  - the surname of the user
- username
  - user name and display name if the user
- href
  - the link to the information of the user
- games
  - a list with all games the user likes
  - game contains name and tags

#### Private Data
- id
  - id of the user


&nbsp;

### Events
Example URL: http://api.[placeholder].com/events

#### Return Value
Returns **list** of all Information about all events

#### Method
- GET

#### Public Data
- name
  - name of the event
- members
  - list of the users that are in the event
  - only the link to the user is saved
- queue
  - list of the users that are in the event
  - only the link to the user is saved
- href
  - the link to the information of the event
- game
  - the game that belongs to thie event
- requirements
  - the requirements that are set for the event
- tags
  - List of all tags that belong to this event

#### Private Data
- id
  - id of the event
- members
  - list of the users that are in the event
  - the ids are saved in the list


&nbsp;

### Events/{eventId}
Example URL: http://api.[placeholder].com/events/1

#### Return Value
Returns information about the event

#### Method
- GET
- PUT
- POST
- DELETE

#### Public Data
- name
  - name of the event
- members
  - list of the users that are in the event
  - only the link to the user is saved
- queue
  - list of the users that are in the event
  - only the link to the user is saved
- href
  - the link to the information of the event
- game
  - the game that belongs to thie event
- requirements
  - the requirements that are set for the event
- tags
  - List of all tags that belong to this event

#### Private Data
- id
  - id of the event
- members
  - list of the users that are in the event
  - the ids are saved in the list


&nbsp;

### Groups
Example URL: http://api.[placeholder].com/groups

#### Return Value
Returns **list** of all Information about all group

#### Method
- GET

#### Public Data
- name
  - name of the group
- members
  - list of the users that are in the group
  - only the link to the user is saved
- maxMember
  - the amout of max members in a group
- href
  - the link to the information of the group
- game
  - the game that belongs to thie group
- requirements
  - the requirements that are set for the group
- tags
  - List of all tags that belong to this group

#### Private Data
- id
  - id of the group
- members
  - list of the users that are in the group
  - the ids are saved in the list


&nbsp;

### Groups/{groupId}
Example URL: http://api.[placeholder].com/groups/1

#### Return Value
Returns the information of the group

#### Method
- GET
- PUT
- POST
- DELETE

#### Public Data
- name
  - name of the group
- members
  - list of the users that are in the group
  - only the link to the user is saved
- maxMember
  - the amout of max members in a group
- href
  - the link to the information of the group
- game
  - the game that belongs to thie group
- requirements
  - the requirements that are set for the group
- tags
  - List of all tags that belong to this group

#### Private Data
- id
  - id of the group
- members
  - list of the users that are in the group
  - the ids are saved in the list