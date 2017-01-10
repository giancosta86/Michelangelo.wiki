*This wiki page is just an internal set of notes about the build process.*

## Versioning

The **VERSION** file within the project directory includes Michelangelo's current version - therefore affecting all the related scripts. It must be manually edited.


## Building the image

Within the project directory:

> ./build.sh

It will also create the **michelangelo** script, which must be a published file for each release. Consequently, **michelangelo** is not versioned.

## Uploading the image to Docker Hub

After running **build.sh** and **docker login**, the current image can be uploaded to Docker Hub via:

> ./upload.sh