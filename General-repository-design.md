Guidelines for this GitHub repository that is associated with the [rtibiocloud DockerHub](https://hub.docker.com/orgs/rtibiocloud/repositories) repository. 
* [CI/CD](https://en.wikipedia.org/wiki/CI/CD) to build Docker images from approved executables
* Command-line executables only that will be containerized as Docker images
* Executables must include `--help` option that prints a usage document to STDOUT
* Code should follow the [Google style guide](https://github.com/google/styleguide/blob/gh-pages/README.md)
* Pre-release development should be done on a non-master repo branch
* Merging a development branch into a master branch must be done by a member of the Code Review committee and only after code review and approval
* Repository Wiki that includes examples/tutorials for using a set of tools to do specific types of analyses