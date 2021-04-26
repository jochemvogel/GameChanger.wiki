For data management I use Firebase and LocalStorage.

I use Firebase to store information about the matches.

For development purposes I use MVC (Model-View-Controller).

# MVC

## Model
A model is the place where all the data is getting fetched (and processed).Right now, this project has four models: fetch, firebase, match & weather. I choose to make the naming of this project consistent, so I don't use **FirebaseModel** for example.

### Fetch
This includes only one function: getResults. It's a simple fetch function that gets a url as parameter and returns the result.

### Firebase
All the firebase configuration can be found here.

### Match
In this model all the firebase/match logic is placed. Functions like getMatchesArray, createMatch & updateMatch can be found here.

An example function:

```javascript
function createMatch(matchInfo) {
    firebase
        .database()
        .ref('matches')
        .push()
        .set({
            id: matchInfo.id,
            team1: matchInfo.team1,
            team2: matchInfo.team2,
            date: matchInfo.date,
            time: matchInfo.time,
            score1: matchInfo.score1,
            score2: matchInfo.score2,
            finished: matchInfo.finished || 'off',
        });
}
```

### Weather
In the weather modal all the weather data is getting fetched. The function returns the results, so they can be used somewhere else

## Views
All the (EJS) views can be found here. Views are the visual part of the application

## Controllers
Controllers are the 'middleman' between the views & models and reacts to user interaction. In this project there are two controllers: admin and matches.

# LocalStorage

The app does not have authentication, so all the 'subscribed matches' are stored in LocalStorage. Those are all the matches the client has enabled his/her notifications for. I check that array client side and when the current user/client is subscribed to a match, they will be notified when there is an update.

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