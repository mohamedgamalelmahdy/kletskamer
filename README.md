# Kletskamer

Free, no-account chat rooms to practise Dutch with other learners.

- Rooms by level: general (all levels), A0–A1, A2, B1, B2 and up
- No sign-up, no email, no phone, no personal data
- Messages are relayed live only: nothing is stored on a server
- Report and block are kept in your own browser
- A Dutch icebreaker question in every room, changing every 10 minutes

Live: https://mohamedgamalelmahdy.github.io/kletskamer/

## How it works

One static `index.html` (HTML + CSS + JS, no build step, no dependencies).

Realtime runs over MQTT-over-WebSocket against a public broker (HiveMQ public,
EMQX public as fallback). A visitor's presence is a retained message holding a
nickname, a level and a room name; it is cleared when they leave or close the
tab. Chat messages are published without the retain flag, so the broker keeps
no history of them. The only data kept in the browser is the nickname, the
level and the local block list, in `localStorage`.
