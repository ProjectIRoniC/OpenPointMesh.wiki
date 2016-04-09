When adding to API Documentation be sure to [Follow the API Documentation Guidelines](https://github.com/ProjectIRoniC/OpenPointMesh/wiki/API-Documentation-Guidelines).

## How to Generate the API Documentation
OpenPointMesh uses [Doxygen](http://www.stack.nl/~dimitri/doxygen/) to generate API documentation from comments written in the source code. The [Doxygen configuration file](https://www.stack.nl/~dimitri/doxygen/manual/config.html) named *[Doxyfile](https://github.com/ProjectIRoniC/OpenPointMesh/blob/master/Doxyfile)* contains all of the configuration options for building the API documentation. There is also a file called *[mainpage.dox](https://github.com/ProjectIRoniC/OpenPointMesh/blob/master/mainpage.dox)* that contains the content for the main page of the documentation. These two files combined with the source code comments makes it easy to generate the OpenPointMesh API Documentation:

1. Checkout a commit from the *[master](https://github.com/ProjectIRoniC/OpenPointMesh/tree/master)* branch
2. In a Terminal navigate to the root directory of the OpenPointMesh repository
3. Enter the command `doxygen`

Doxygen does all the work and creates a folder called *doxygen_generated_documentation* that contains all of the documentation.

## How to Upload the generated API Documentation to github
In order to upload the generated API Documentation to the github website we make use of a script from another repository located [here](https://github.com/X1011/git-directory-deploy). This script named *[DeployAPIDocsGithub.sh](https://github.com/ProjectIRoniC/OpenPointMesh/blob/master/DeployAPIDocsGithub.sh)* may need to be updated from time to time.

1. In a Terminal navigate to the root directory of the OpenPointMesh repository where documentation has been generated
2. Enter the command `./DeployAPIDocsGithub.sh -c DeployAPIDocsGithub.config`

The script will upload all of the generated documentation to the *[gh-pages](https://github.com/ProjectIRoniC/OpenPointMesh/tree/gh-pages)* branch allowing the documentation to be viewed on the [OpenPointMesh API Documentation](http://projectironic.github.io/OpenPointMesh/) website.