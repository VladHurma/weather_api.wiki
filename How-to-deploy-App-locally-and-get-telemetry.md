### First of all, you need to have installed:
-**Ruby**

-**Ruby on Rails**

-**Docker**


### Run zipkin instance:
Zipkin is used to visualise application traces, analyze them, and improve API in next versions.
To run it perform following command in your terminal:

```bash
docker run -d -p 9411:9411 openzipkin/zipkin
```

Now on the [http://localhost:9411/](http://localhost:9411/) you can see zipkin dashboard!

### Run rails app:
Before run following commands, please, install gems with: `bundle install`, to avoid problems.

To run application with working metrix - use following command:

```bash
env OTEL_TRACES_EXPORTER=zipkin rails server
```

**Either**, if you change zipkin instace port, you should use current variable: `OTEL_EXPORTER_OTLP_ENDPOINT`:

```bash
env OTEL_EXPORTER_OTLP_ENDPOINT="http://localhost:<YOUR PORT IS HERE>" rails server
```

Here you are, everything should work perfectly!
Now you can reed [usage documentation](https://github.com/VladHurma/weather_api/wiki/API-user-guide).