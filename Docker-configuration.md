**Docker**

Every service got it's own Dockerfile which allows you to run this service independently.

To **run single service** go inside service directory and type:
- docker build -t 'your specific name for build' .
- docker run 'your specific name for build'

There is also docker-compose.yml file which includes configuration to **run all services** by one command. To do this you need to go to the AnnouncementProcessor directory and type:
- docker-compose up