## Organization for Frontend Components:

- `Root`
  - `App`
    - `ServerNav` // navigates to different servers when clicked
      - `Server`
    - `ProfileNav` // contains accord tag, profile picture, and settings 
    - `[ Main Component ]`

## Organization for Frontend Routes:
_the following routes will be defined in the App Component and will be rendered within `[ MAIN COMPONENT ]`._<br>
_the `ServerNav` and `Server` components will not be rendered for `/`, `/signup`, or `/login` routes._

### Auth Routes:

`/signup`
- `SessionForm`

`/login`
- `SessionForm`

### Protected Routes:

`/@me`
- `FriendNav`
  - `User`
- `FriendList`
  - `Friend`

`/@me/:dm_id`
- `FriendNav`
  - `User`
- `ChatHeader`
  - `SearchBar`
- `Chat`
  - `Message`
  - `MessageBox`

`/channels/:channelId`
- `ChannelNav`
  - `Channel`
- `ChatHeader`
  - `SearchBar`
- `Chat`
  - `Message`
  - `MessageBox`
- `MemberNav`
  - `User`

`/discovery`
- `ServerGenres`
  - `ServerGenre`
- `ServerIndex`
  - `ServerIndexItem`

### Other Routes:
`/`
- `Splash`

### Modals:
- settings
- profile