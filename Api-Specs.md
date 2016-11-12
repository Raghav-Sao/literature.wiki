# Api spec includes:

- Endpoints
- Request
- Response
- Code flow:
 - Validations
 - High level logic, with controller, services flow.
 - Redis data operations


---

__Note:__ In little hurry, so can't really update the spec just now. Please keep in mind below few things while writing code:

- Renderer controllers(those who render html/twig) should be wrapper around the api controllers
- Keep controller very very light, all things goes into service
- No string literals, use constant classes everywhere


---

## Home page (Renders html)

__API__

- `/`

__Request__

- NA

__Response__

- Renders home page

  Here, the user will have access to start new game, like to `/game/start`.
  Also, other information on how to join a game etc.

__Validations__

- If user already active into a game, then redirect to the _running_ game page
- If the game is expired or over, flush those redis keys and then continue serving the index page

__High level logic__

- DefaultController.index()

__Redis operations__

- NA

--

## Start new game

__API__

- `/game/start`

__Request__

- NA

__Response__

- Renders _initial_ game page

  On this page, it will show options to invite other 3 players(human/bot)
  Also, It will have small chat window.
  From backend, start a pusher channel with given uniqueGameId, and from front-end subscribe the user to this channel for all notifications.

__Validations__

- If user already active into a game, then redirect to the _running_ game page

__High level logic__

- GameController.start -> GameService.start
- PusherService.createChannel()

__Redis operations__

- `<uniqueGameId>: createdAt:1478716254 usersCount:1 U1:<user1SessId>`


---

## Join a game

__API__

- `/game/<gameId>/join/<userSerialNumber(U2|U3|U4)>`

__Request__

- NA

__Response__

- Renders _initial_ game page

  These users won't have access to invite others, but can participate in chat window.
  From front-end subscribe this new user to the game pusher channel for all notifications.

__Validations__

- Check if game is valid, else redirect to home page with proper message
- If user already active into a game, then redirect to the _running_ game page

__High level logic__

- GameController.join -> GameService.join
- GameService.redirectIfUserActiveInAGame()

__Redis operations__

- `<uniqueGameId>: createdAt:1478716254 usersCount:2|3|4 U1:<user1SessId> UN:<userNSessId> ..`
