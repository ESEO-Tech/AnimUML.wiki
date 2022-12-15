[CI/CD](https://en.wikipedia.org/wiki/CI/CD) is currently configured in [`.gitlab-ci.yml`](../../blob/master/.gitlab-ci.yml) (at root of repository) for use with [GitLab](https://about.gitlab.com/).
It could be ported to another CI/CD framework.

This GitLab configuration file runs the tests, and deploys coverage reports.
Here are a few remarks:
* test execution is separated into 4 sets
  * for potential parallel execution
* some tests require specific services
  * [PlantUML](https://plantuml.com/)
    * to test PlantUML diagram generation
  * [OBP-EMI](http://www.obpcdl.org/)
    * to test OBP verification
    * to test connection to EMI and bisimulation with AnimUML
