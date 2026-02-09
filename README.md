# Musicify

Musicify is the brain-child of a tortured artist who has sucky design skills and even worse coding skills. Most of the UI has been built, but you've been brought in to actually make it DO something.

> **Tip:**
> This file will be a lot easier to read in a markdown previewer.

## Getting Started

Run `npm install` and then `npm run dev` run this project locally at `http://localhost:9107`.

## Context

#### Purpose

The primary purpose of this assignment is to assess your ability to cleanly compose reuseable components and use state management.

The secondary purpose of this assignment is to provide a codebase from which to build on your next live-coding interview. We'll ask you to add additional functionality to your take-home submission. (Psssst... this is a hint that the better your code is, the more advantage you'll have in the next interview.)

#### Rules

There are no rules. You may accomplish this however you deem fit.

- This includes any refactors you would like.
- You may install/uninstall any package you like.
- You may use any state management solution you like.
- You may use any CSS solution you like.
- Several directories in `/api/*` have a `_do-not-touch.md` file in them. These probably shouldn't be touched, but you can if you feel strongly that it is necessary. (We honestly don't think it will be. No tricks.)

## Assignment (Requirements)

Here, we'll break down what we'd like you to accomplish, by parent element or page.

> **Hint**
> Each step/page builds on the previous one. Maybe read through this whole README before starting,
> to make sure you understand the "big picture".

### All songs Page

This is what the "All Songs" page should look like:
![All Songs Page](./README/page-all-songs.jpg)

1. Songs should be loaded via `getSongs()`. Use any state management solution you like.
2. Song liked/disliked state should be indicated via button state. (Examples of liked/disliked state below.)
3. Buttons should have "toggle" effect. So clicking "like" twice should like activate, then deactivate the "like button"
4. Only "like" or "dislike" maybe active at a time. (i.e, if you select "like" and then "dislike", only the "dislike" button should be activated.)

Liked state example:
![Liked Song](./README/song-liked.jpg)

Disliked state example:
![Disliked Song](./README/song-disliked.jpg)

### Liked Songs Page

![Liked Songs Page](./README/page-liked-songs.jpg)

1. Load playlists via `getPlaylists()`. Use any state management solution you like.
2. Display the loaded playlists.
3. Only display songs that have been liked on the "All Songs" page.
4. The selected playlist should be displayed in the closed dropdown, and in the open dropdown. (See screenshots below.)
5. The "select playlist" dropdown should have toggle effect. Selecting a song's already selected playlist should unselect that playlist for the song in question.

**Open dropdown without an item selected**
![Closed Dropdown](./README/unselected-dropdown.jpg)

**Open dropdown with an item selected**
![Open Dropdown](./README/selected-dropdown.jpg)

> **Tip:**
> The `<SongSortSelect />` isn't hooked up. You can leave it alone.

### User Profile Dropdown

![User Profile Dropdown](./README/user-profile-dropdown.jpg)

**Under "Song Statistics"**

1. Show the user's total "liked songs", as selected on the "All songs" page.
2. Show the user's total "disliked songs", as selected on the "All songs" page.

**Under "My Playlists"**

3. Show the total number of songs assigned to each playist, as selected by the user on the "Liked Songs" page. 4. Show 0 by default, if no songs have been assigned to a given playlist.

> **Tip:**
> The "logout" button isn't hooked up. You can ignore it.
> The playlist item "right arrow" button isn't hooked up. We want it rendered, but it doesn't need to do anything.
