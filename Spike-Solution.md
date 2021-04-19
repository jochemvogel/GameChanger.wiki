# What is a Spike Solution?
A spike solution is a well documented way of testing out a core concept in code. It’s usually a throw-out piece of code to make sure the idea you’ve got will work out.

Reflect some of the data from the external API in a frontend view. The first step is to have your server consume data from the external source. Then you'll want to send that data to user. Finally, the frontend should deal with the data and show some HTML content.

# What is my Spike Solution

I want to have a chat for every game. Each game has a match id. I'd like to try to add a 'socket room' for every match id. Besides that I want to try to have the chat server-side rendered. I've made a client-side chat before, but I've never made a server-side chat.

Every match already has a detail page. On the bottom of the page I'll make the chat. Preferably all the messages will be stored in some storage, but this will be the last thing I'll do (because of time).

# What if I can't do it
The least I want to have is a working chat application. So when it will take too much time I'll first make a working chat application (in a separate `chat.html`).