At first, download [this compose file](https://raw.githubusercontent.com/Ques-Study/WeatherCalendarServer/develop/docker/wcprj)

1. Run services
$ docker-compose -f wcprj up -d

2. Enter test environment
$ docker attach wc

3. Stop services
$ docker-compose -f wcprj down