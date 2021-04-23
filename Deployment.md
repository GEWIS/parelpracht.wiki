Deployment is done via Docker. There should be a most recent image on the GEWIS Docker registry. If this is not the case, shame on the current maintainer!

# Building the images
Building the images is fairly easy. Of course, you will need Docker for this.
1. Create a new folder, e.g. `parelpracht`.
2. In this folder, clone both the client and the server repo, such that you have two folders in this new directory: `./parelpracht/parelpracht-server` and `./parelpracht/parelpracht-client`. **Do not change the name of these folders, otherwise the compose file cannot find the repositories!**
3. Go in the `parelpracht-client` folder and run `docker-compose build`. This will build both repositories into an image.

# Running the stack
1. Set all environment variables, as [https://github.com/GEWIS/parelpracht-server/wiki/Environment-variables](described in the Server wiki).
2. Change the image locations accordingly. This is not necessary if you do not want to push the images to a registry.
3. If you need a database, uncomment the database service.
4. Run `docker-compose up`.