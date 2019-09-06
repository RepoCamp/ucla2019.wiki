## Running with Docker Compose

1. Clone the ucla2019 github repo and cd to that location: 
  1. `git clone https://github.com/RepoCamp/ucla2019.git`
  1. `cd ucla2019`

2. To start:

```sh
docker-compose run web rails db:setup
docker-compose up
```
    Rails will be running on port 3000.

3. To run the test suite ("specs"), leave the processes running that you started with `docker-compose up` and open a new terminal window, then run:
```sh
docker-compose run web rspec
```
4. To use byebug:
  * After hitting the byebug in your code, run docker ps to get the id for the web container. Copy that id and then run:
```sh
docker attach 943094304
```
  * Hit enter and you'll be in the byebug.

5. You'll find the bundled gems in the `./bundle` folder. This
folder is gitignored to avoid commiting it.
