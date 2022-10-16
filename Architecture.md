## Languages/frameworks/libraries/services/APIs

- **Frameworks:** Next.js and React
- **Language:** Typescript
- **Libraries:**
  - Next-Auth
  - Axios
- **APIs:** Spotify Web API
- **Package Manager:** Yarn
- **What each person will work on:**
  - Dalton: configuration of infrastructure/build tools, Next setup, API routes
  - Kevin:
  - Mason:
  - Sophie:

## Deployment

To deploy the application, we’ll be using Vercel. Vercel has a GitHub integration that allows for continuous deployment, so any commit pushed to the main branch will auto-trigger a deployment. We will use branch protection rules + PR reviews to ensure only high-quality code is deployed.

## Virtual Machines

## SPA/Traditional

It’s a mix - React is SPA but Next.js adds traditional routing features.

## URLs

### Primary Feed

The primary feed is the core feature of the app. In a shift from our original designs, we’ve decided to merge both the “feed” and “forums” concept into one cohesive page. An optional ID parameter will allow for permalinking to an individual post, as well as allowing the comments/reactions to be displayed.

- [/](https://github.com/SCCapstone/DKMS/wiki/Design#feed)
  - [/post/[id]](https://github.com/SCCapstone/DKMS/wiki/Design#forum)

### Profile

Going to `/profile` will redirect to the current user’s profile; any other profile will open via the username.

- /profile (redirect to current user’s profile)
- [/profile/[id]](https://github.com/SCCapstone/DKMS/wiki/Design#profile)

### Settings

No arguments are needed for the settings page.

- [/settings](https://github.com/SCCapstone/DKMS/wiki/Design#settings)

### Search

Search will be handled in two ways: a search query followed by a single optional scope (artist, song, playlist, or user). If no scope is provided, the query will be applied to all possible categories.

- [/search](https://github.com/SCCapstone/DKMS/wiki/Design#search)
  - /[search-query]/[scope]

## REST API

## Views

### PrimaryMenu

<img src="public/images/architecture/primary-menu.png" height="300">

### Sidebar

<img src="public/images/architecture/sidebar-menu.png" height="300">

### Feed

<img src="public/images/architecture/feed.png" width="400">

### FeedItem

#### Without Image

<img src="public/images/architecture/feed-item-without-image.png" width="400">

#### With Image

<img src="public/images/architecture/feed-item-with-image.png" width="400">

### ForumItem

<img src="public/images/architecture/forum-item.png" width="400">

### AlbumDisplay

<img src="public/images/architecture/album-display.png" height="200">

### FriendsList

<img src="public/images/architecture/friends-list.png" height="250">

### NotificationsList

<img src="public/images/architecture/notifications-list.png" height="300">

### PlaybackControls

<img src="public/images/architecture/playback-controls.png" width="400">

## Database Schema

![Tables](https://user-images.githubusercontent.com/71657089/196059811-c9c08921-076d-4a12-9d9b-88db68456eb2.png)

## Common Queries
