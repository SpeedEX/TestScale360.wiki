### Local Docker

* go to todo-api-360/ directory
* run command `sbt assembly`
* run command `sbt docker:publishLocal`
* run command `docker run -p 9000:9000 --rm todo-360-app:0.1`

### Remote Docker

On local machine
* go to todo-api-360/ directory
* run command `sbt assembly`
* run command `sbt docker:publish`
On remote machine (production machine)
* run command `docker pull speedex/todo-360-app:0.1`
* run command `docker run -p 9000:9000 --rm todo-360-app:0.1`


The endpoint url is http://localhost:9000