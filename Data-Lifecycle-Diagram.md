<details>

<summary>Data Lifecycle Diagram</summary>

![Data Lifecycle](https://i.ibb.co/3kgP4T8/data-lifecycle-diagram.png)

</details>

# Socket Events

I divided each event in three sections:

1. **Emit** - This is basically the trigger. The user/admin does something that will emit a message to the server
2. **On** - This is the listener. When there is an event: do this.
3. **WSS** - This is the code on the Web Socket Server.


## match-updated
When a match is updated this event will be fired/emitted. It takes the match (object) as parameter.

### Code

#### Emit
```javascript
function updateGame(id, team1, team2, score1, score2, finished) {
    const match = {
        id,
        team1,
        team2,
        score1,
        score2,
        finished,
    };

    socket.emit('match-updated', match);
}
```

#### On
```javascript
socket.on('match-updated', (match) => {
    let subscribedMatchesArr = localStorage.getItem('subscribedMatches');
    subscribedMatchesArr = JSON.parse(subscribedMatchesArr);
    if (subscribedMatchesArr === null) {
        return;
    }

    const clientIsSubscribed = subscribedMatchesArr.includes(match.id);
    if (!clientIsSubscribed) {
        return;
    }

    newNotification(
        `${match.team1} - ${match.team2} (${match.score1}-${match.score2})`,
        `Game is updated!`,
        match
    );
}
```

#### WSS
```javascript
socket.on("match-updated", (match) => {
    socket.broadcast.emit("match-updated", match);
});
```


### chat-message
When there is a new chat message this event will be fired/emitted. It takes the userName, chatMessage and the matchId as parameters.

### Code

#### Emit
```javascript
if (chatMessage !== '') {
     socket.emit('chat-message', userName, chatMessage, matchId);
     addMessage(userName, chatMessage, true);
     localStorage.setItem('userName', userName);
     e.target[1].value = '';
}
```

#### On
```javascript
socket.on('chat-message', (name, message, socketMatchId) => {
    const currentMatchId = getMatchId();

    if (currentMatchId === socketMatchId) {
        addMessage(name, message, false);
    }
});
```

#### WSS
```javascript
socket.on("chat-message", (userName, chatMessage, matchId) => {
    socket.broadcast.emit("chat-message", userName, chatMessage, matchId);
});
```

### new-match
When there is a new match created this event will be fired/emitted. No parameters, just the event.

### Code

#### Emit (server-side)
```javascript
function postAddMatch(req, res) {
    Match.createMatch(req.body);

    socket.emit('new-match');

    res.redirect('/admin');
}
```
#### On
```javascript
if (typeof newMatchBox !== 'undefined') {
    socket.on('new-match', () => {
        newMatchBox.hidden = false;
    });
}
```

#### WSS
```javascript
    socket.on("new-match", () => {
        socket.broadcast.emit("new-match");
    });
```