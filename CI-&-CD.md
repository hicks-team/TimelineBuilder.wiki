## Integration

Github actions can run gradle build

## Delivery

### Docker Image

Can deploy to docker. Jib can make it easy to build a docker image and publish it to dockerhub.

Pull and run image:

`docker pull <appname>`

`docker run -p 8080:8080 <appname>`

### Auto Update Docker Container

Can also go a step further and use one of these to automatically poll dockerhub for newer versions of the image, grab it, and restart the container with the new version.

**Options:**

https://github.com/containrrr/watchtower/

run it: 

`docker run -d --name watchtower -v //var/run/docker.sock:/var/run/docker.sock containrrr/watchtower`

or

https://github.com/pyouroboros/ouroboros

run it:

`docker run -d --name ouroboros -v //var/run/docker.sock:/var/run/docker.sock pyouroboros/ouroboros`