## Developers-side improvements:
| To improve | Possible resolution | Description |
| :---: | :---: | --- |
| Telemetry | Custom implemetation, DB, Grafana | Unfortunately, right now OpenTelemetry [doesn't support metrix](https://opentelemetry.io/docs/languages/ruby/instrumentation/#metrics) for Ruby. As the resolution, we can write simple custom metrix tracker, that will write data to DB and connect it to [Grafana](https://grafana.com/). It is simple and friendly dashboard maker to track problems and statistics with visual interpretation. |
| Error track | Sentry | [Sentry](https://docs.sentry.io/platforms/ruby/guides/rails/) is a good service to track errors for fast improvements and fixes. |
| Requests | Cache by location | Using telemetry information, we can investigate is there repeatable location requests, to avoid extra money spend on requests to the OpenWeatherMap API. |
| Response data | OpenWeatherMap | OpenWeatherMap API has a lot of information that can be used by users. |
| Authorisation | Rails tokens | Tokens, to personalize data for users(ex. scales) and avoid DOS & DDOS attacks. |
| Tests | Github CI | Will help to avoid porduction bugs. |

## Buisness-side improvements:
| To improve | Users profit | Description |
| :---: | :--- | --- |
| Personalized data | Predefined scales, predefined locations, extra data, etc. | Possible functionality for donators/for free. |
| Publick improvements plan | Possibility to offer ideas, transparency. | Will help to make product more valuable for clients, will generate close-knited relations between users and developers. |
| Support chat | Fast reaction on problems | Will help to keep users with our service. |