# What is a Spike Solution?
A spike solution is a well documented way of testing out a core concept in code. It’s usually a throw-out piece of code to make sure the idea you’ve got, will work out.

# What is my Spike Solution

I want to have a chat for every game. Each game has a match id. I'd like to try to add a 'socket room' for every match id. Besides that I want to try to have the chat server-side rendered. I've made a client-side chat before, but I've never made a server-side chat.

Every match already has a detail page. On the bottom of the page I'll make the chat. Preferably all the messages will be stored in some storage, but this will be the last thing I'll do (because of time).

# What if I can't do it
The least I want to have is a working chat application. So when it will take too much time I'll first make a working chat application (in a separate `chat.html`).

# Outcome
It took some time, but it did work. Tried a lot and in the end I was able to make it work.

![Chat example](https://i.ibb.co/ZGvQHhG/Screenshot-2021-04-19-at-15-09-11.png)

I added

```html
<script>
    const chatSection = document.getElementById('chat');
    const chatForm = document.getElementById('chat-form');
    const messages = document.querySelector('#chat > ol');
</script>
```

On the bottom of the `details.ejs`. Because of that I can use the variables in the client-side JavaScript. Didn't know that that was possible at all, but now I do.

In `chat.js` I can select the `chatForm` for example:

```js
chatForm.addEventListener('submit', (e) => {
    e.preventDefault();

    let userName = e.target[0].value;
    let chatMessage = e.target[1].value;
    const matchId = getMatchId()

    if (chatMessage !== '') {
        socket.emit('chat-message', userName, chatMessage, matchId)
        addMessage(userName, chatMessage, true)
        localStorage.setItem('userName', userName)
        e.target[1].value = ''
    }
})
```