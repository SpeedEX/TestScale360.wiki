### Local Docker

* go to todo-api-360/ directory
* run command `sbt assembly`
* run command `sbt docker:publishLocal`
* run command `docker run -p 9000:9000 --rm todo-360-app:0.1`
