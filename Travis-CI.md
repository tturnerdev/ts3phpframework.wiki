## Travis CI
We use [Travis CI](travis-ci.org) for continuous integration and build testing for commits and pull requests.

When a branch is pushed a pull request is opened on GitHub, a test build will be triggered for the target commit.
GitHub shows pull request test build result, but you can also view all build results at:
https://travis-ci.org/ronindesign/ts3phpframework/branches

**Targeting**

- PHP: 5.6, 7.0, 7.2, nightly
- Database: Standalone (sqlite), Maria DB
- TeamSpeak3: Latest
- OS: Linux



**Test / Troubleshoot Locally**

Ref: [How to run Travis CI locally](https://stackoverflow.com/questions/21053657/how-to-run-travis-ci-locally) | [Troubleshooting Locally in a Docker Image](https://docs.travis-ci.com/user/common-build-problems/#Troubleshooting-Locally-in-a-Docker-Image)

Example command history:
```shell
BUILDID="build-$RANDOM"
INSTANCE="travisci/ci-garnet:packer-1512502276-986baf0"
docker run --name $BUILDID -dit $INSTANCE /sbin/init
docker exec -it $BUILDID bash -l
```

Now you should be inside of the docker container shell:
```shell
# su - travis
$ phpenv global 5.6
$ git clone --depth=50 https://github.com/ronindesign/ts3phpframework.git ronindesign/ts3phpframework
$ cd ronindesign/ts3phpframework
$ git fetch origin +refs/pull/3/merge
$ git checkout -qf FETCH_HEAD
$ composer install
$ phpunit
```
