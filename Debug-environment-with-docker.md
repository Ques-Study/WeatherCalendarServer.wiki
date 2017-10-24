At first, download [this compose file](https://raw.githubusercontent.com/Ques-Study/WeatherCalendarServer/develop/docker/wcprj)

1. Run services
$ docker-compose -f wcprj up -d

2. Enter test environment
$ docker attach wc

* Change host of mongodb into "wc_mongo" in file "/models/mongoose-utils.js"
* Host URL: "127.0.0.1:3000"

3. Stop services
$ docker-compose -f wcprj down