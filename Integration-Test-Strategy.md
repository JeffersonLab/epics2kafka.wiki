Using Docker containers for integration testing is great, but there are two logical ways to approach it:
- Using `docker compose`
- Using a Docker API wrapper such as [testcontainers](https://www.testcontainers.org/) or [docker-java](https://github.com/docker-java/docker-java) (other languages have their own wrappers too)

This has been discussed before [here](https://medium.com/codex/python-integration-tests-docker-compose-vs-testcontainers-94986d7547ce).

You can also use both together.  The `testcontainers` library has limited support for launching from a compose file.   Similarly, if you manually launch via `docker compose` nothing is stopping you from using the `docker-java` library to then control the containers from within your tests.

When troubleshooting tests, I've found the `docker compose` route to be nicer because you can launch the containers you need and leave them running while you run your tests over and over.  With the `testcontainers` approach you're constantly stopping and starting containers each time you run tests, which is slow.

Another advantage of the `docker compose` route is you can define a dedicated tester container to run the tests in.   I don't believe this is a readily available mode of operation with `testcontainers`.  This is a somewhat more complicated use-case, but important when the test runner must run in the same network as the containers the test depend on.  For example, EPICS CA uses UDP broadcasts to communicate by default, which only reliably works if on the same network subnet.   Note: there are workarounds like using `host mode` when launching containers, or using a CA Nameserver or CA Gateway, or avoiding the CA protocol and using execInContainer instead, but these workarounds seem worse than simply running tests in a new test runner container in the same network.

Another advantage of `docker compose` is I'm already using it for development and demo purposes.  Using docker compose for integration testing means I don't need to learn a wrapper API and all it's idiosyncrasies.