# Some Ideas

- weather-station includes packages ..-server and ..-sensors
- weather-station binary has flags e.g.
  - `sensors-read-update [60s]`
  - `start-server [true]`
  - `start-sensors [true]`
- server exposes config to client app over rest e.g.
  - GET `/config` returns `{ read-update: '60s' }`