# BlogSpace

BlogSpace is a small web app that lets users view and create blog posts.  
It fetches the first 5 posts from a public REST API and displays them on the page.  
Users can submit new posts using the form, and the app updates instantly by adding the new post to the top of the list.

## Features
- Fetch and display posts from a REST API
- Create new posts using a form
- Add new posts to the page instantly using JavaScript (no page refresh)
- Clean UI with a fixed navbar and Google Fonts

## Technologies Used
- HTML5
- CSS3
- JavaScript
- Fetch API (GET + POST)
- JSONPlaceholder API via Scrimba proxy

## How It Works
1. On page load, the app fetches 5 posts from:
   https://apis.scrimba.com/jsonplaceholder/posts

2. Posts are stored in an array and rendered to the page with JavaScript.

3. When the user submits the form:
   - The data is sent as a POST request to the same API.
   - The returned post is added to the top of the list.
   - The form is automatically cleared after submission.

