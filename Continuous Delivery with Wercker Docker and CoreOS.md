1. [Docker Hub](https://hub.docker.com)
  1. Register an account
  2. Create an organization (ex. LotusTM)
  3. Create a repo (ex. Kotsu) (Note: you must have owner rights on repo)
2. [Wercker](http://wercker.com)
  1. Register an account
  2. Create an app
  3. Go to Settings and set following *protected* environment variables in Pipeline section:
    * DOCKER_USER - your username on hub.docker.com
    * DOCKER_PASSWORD - your password...
    * DOCKER_EMAIL - your email...
    * DOCKER_IMAGE_NAME - image name in following format org/repo (Note: you should not specify sha fingerprint here)

