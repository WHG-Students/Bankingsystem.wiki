## Prerequisites
* Install [NodeJS][1] version 12 or higher.
* Install npm version 6 or higher (should come with the nodejs download)
* Install yarn by entering `npm i -g yarn`
* Install lerna by entering `npm i -g lerna`
* Install the [Docker Engine][2] and then [Docker Compose][3]

## Running the project
* Run `lerna bootstrap --hoist` (Required after dependencies change)
* Run `docker-compose up`

_The API will start on port 3000 and the Panel on port 8080_

[1]: https://nodejs.org/en/download/
[2]: https://docs.docker.com/engine/install/#server
[3]: https://docs.docker.com/compose/install/