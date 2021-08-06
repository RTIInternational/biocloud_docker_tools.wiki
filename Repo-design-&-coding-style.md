**General repository design**

Guidelines for this GitHub repository that is associated with the [rtibiocloud DockerHub](https://hub.docker.com/orgs/rtibiocloud/repositories) repository. 
* [CI/CD](https://en.wikipedia.org/wiki/CI/CD) to build Docker images from approved executables
* Command-line executables only that will be containerized as Docker images
* Executables must include `--help` option that prints a usage document to STDOUT
* Code should follow the [Google style guide](https://github.com/google/styleguide/blob/gh-pages/README.md)
* Pre-release development should be done on a non-master repo branch
* Merging a development branch into a master branch must be done by a member of the Code Review committee and only after code review and approval
* Repository Wiki that includes examples/tutorials for using a set of tools to do specific types of analyses

<br><br>

**Coding style**

* Require style checkers be applied before code review and release. For example, run [PyLint](https://github.com/PyCQA/pylint) for Python scripts and [lintr](https://github.com/jimhester/lintr) for R code.
* Require the use of third-party argument parsing tools such as `argparse` for [R](https://cran.r-project.org/package=argparse) and [Python](https://docs.python.org/3/library/argparse.html#module-argparse).


<br><br>

**File naming convention**

Follow the [file naming style guide](https://github.com/RTIInternational/bioinformatics/wiki/S3-Best-Practices#file-naming-style-guide) in the S3 Best Practices wiki.