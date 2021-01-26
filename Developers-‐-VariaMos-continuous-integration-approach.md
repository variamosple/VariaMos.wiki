# VariaMos development workflow

The next figure shows the VariaMos development workflow strategy. This strategy is based on a [forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow).

![CI](https://i.ibb.co/h800cx7/Architecture-CI-2.png)

## Branches

The branches presented in the previous figure are explained next.
* **variamos/main:** it is the main branch. This branch is used to contain the VariaMos stable versions and generate the new releases.
* **variamos/development:** it is the development branch. This branch is used to receive the new features or functionalities. These features are tested in order to provide more stable versions.
* **developer/variamos/development:** it represents the developer own repo, in which each developer develops the new functionalities or [internal plugins](https://github.com/VariaMosORG/VariaMos/wiki/Plugin-Documentation).

As you can see in the previous figure, developers have to fork the variamos/development branch, in order to develop their own functionalities. We suggest you to read the [forking workflow](https://www.atlassian.com/git/tutorials/comparing-workflows/forking-workflow) documentation in order to understand how this approach works.

Finally, you can see that there are three main processes in the VariaMos development workflow figure. These three processes will be explained next.

## Process #1
1. Once a developer pull-request is submitted (to the variamos/development branch), a VariaMos reviewer checks and accepts the pull-request. 
2. Automatically, GitHub executes two actions.
   * **Unit tests:** this action checkouts the current project code, installs the npm dependencies, runs the lints, and executes the unit tests. This action code can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/.github/workflows/unit_tests.yml).
   * **End-to-end tests:** this action checkouts the current project code, installs the npm dependencies, runs the VariaMos application in the port 8080, and executes the cypress end-to-end tests. This action code can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/.github/workflows/integration_tests.yml).
3. If both actions are success, GitHub will mark the commit with a green mark. Otherwise, it will mark the commit with a red mark, and the reviewer communicates the result to the developer in order to fix the errors.

## Process #2
1. Once a while, a VariaMos reviewer creates a pull-request between the variamos/development branch, and the variamos/main branch. This is with the intention of generating new releases.
2. Automatically, GitHub executes two actions.
   * **Unit tests:** this action checkouts the current project code, installs the npm dependencies, runs the lints, and executes the unit tests. This action code can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/.github/workflows/unit_tests.yml).
   * **End-to-end tests:** this action checkouts the current project code, installs the npm dependencies, runs the VariaMos application in the port 8080, and executes the cypress end-to-end tests. This action code can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/.github/workflows/integration_tests.yml).
3. If both actions are success, GitHub will mark the commit with a green mark. Otherwise, it will mark the commit with a red mark, and the reviewer communicates the result to the VariaMos team in order to fix the errors.

## Process #3
1. Once a while, a VariaMos reviewer creates a new tag and a new release over the variamos/main branch.
2. Once a new release is created, GitHub automatically executes an action.
   * **Publish Docker Images:** this action checkouts the repo code, and pushes new docker images (based on the current version code) to DockerHub. It generates two images, one with exactly the same tag version of the current release tag, and another one tagged with _latest_. This action code can be found [here](https://github.com/VariaMosORG/VariaMos/blob/main/.github/workflows/docker_hub.yaml).

The main idea with the process #3 is that anyone can install the VariaMos latest version with just one command (with the use of an updated DockerHub image). An example can be found [here](https://github.com/VariaMosORG/VariaMos/wiki/Users-%E2%80%90-VariaMos-installation).

Finally, all those processes support a [continuous integration](https://en.wikipedia.org/wiki/Continuous_integration) approach.

**Note:** all the executed action results can be found [here](https://github.com/VariaMosORG/VariaMos/actions).