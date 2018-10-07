# Farm Testing
![Farm Testing Demo](img/FarmTesting.gif?raw=true)

TODO general explanation

## Running a test
In order to run a test, navigate to `Testing -> Run`. Additionally, a certain setup is necessary:
*  Select at least one device in the `Devices` menu bar. Make sure all devices are listed under `Devices`.
*  Select a testing tool configuration under `Tools`. See [Adding a custom testing tool](#adding-a-custom-testing-tool) for adding one.
*  Under `Configuration` you can specify the number of total tests and the number of retries on failure. You can also pass additional tool parameter in the text area. **Note:** You should not configure here the output or input directory or device serial number. This highly depends on your overall setup, but these are parameters which should be managed by the Docker setup. The device serial number will be passed as parameter by the farm.
*  Under `APK` you can upload a single Android .apk file or a .zip archive containing multiple Android .apk files.
*  If all the former mentioned conditions are satisfied, you can run the test.
*  In the `Results` section a tab for each single test run, specified by the number of tests, will appear. They will update the stdout and stderr of the running container in real-time up to a certain limit of overall characters for each run. When all runs are finished the `Download test results` button appears. Once a test is executed, you can see the test in the `Testing -> Jobs` overview.


## Adding a custom testing tool
When navigating to `Testing -> Run` you can add over the +-Button a custom testing tool with the following properties:
*  **Name:** A name of the length 3 to 20 alphanumeric lowercase characters. The alphanumeric lowercase character constraint is necessary, because the name is used to tag the Docker image, which will be created. Therefore, the name has to conform the Docker tagging policy.
*  **Tool git repository:** The git URL for your testing tool. You can also specify private repositories by using token authentication and adjusting the URL. See [here](https://docs.gitlab.com/ee/user/profile/personal_access_tokens.html) for how to generate a personal access token for GitLab. A URL with token authentication in GitLab most likely looks like `https://oauth2:<TOKEN>@<YOUR-REPOSITORY>.git`, but this may vary from GitLab version to version. See [here](https://help.github.com/articles/creating-a-personal-access-token-for-the-command-line/) for how to generate a personal access token for GitHub. A URL with token authentication in GitHub looks like `https://<USERNAME>:<TOKEN>@github.com/<YOUR-REPOSITORY>.git`.
*  **Git commit or branch:** The desired commit or branch for the specified testing tool.
*  **Additional parameters:** Optional additional parameters you would like to pass to your Docker environment. This may be useful if you want to define certain properties like dependencies.
*  **Docker repository for the execution environment:** The URL for the Docker repository specifying the environment and setup in which the testing tool will be executed. This can be a git URL or URL to a Docker Hub repository, everything that conforms to [Docker building with a URL](https://docs.docker.com/engine/reference/commandline/build/#build-with-url).


## Test job overview
![Farm job overview](img/JobOverview.png)

The test job overview shows all executed test jobs with the corresponding id, start date, time, test configuration name, number of succesful runs / number of total runs and status. If a test job succesfully finished the test results can be downloaded. If a test job failed (e.g. in the Docker building phase) no test results can be downloaded, but the error message can be seen.


# Software Architecture

## Test job execution
The following depicts the test job execution in detail. It is assumed that the user executed a test like described in [Running a test](#running-a-test) with _n_ devices, number of total runs _k_ and the overall number of retries on failure _r_.
1.  If a .zip archive was uploaded, it will be unzipped.
2.  **Building the Docker image**: The Docker image will be built based on the provided Docker repository. The (1) name, (2) tool git repository and (3) tool git commit or branch will be passed as build arguments:
    ```Bash
    docker build \
    --build-arg GIT_REPOSITORY=${TESTING_TOOL_GIT_REPOSITORY} \
    --build-arg TOOL_COMMIT_DEF=${TESTING_TOOL_GIT_COMMIT} \
    --build-arg TOOL_FOLDERNAME=${TESTING_TOOL_NAME} \
    -q -t "${DOCKER_IMAGE_TAG}" ${TESTING_TOOL_DOCKER_REPOSITORY}
    ```

    The intention is to do as much work as possible before creating and starting the container (see next steps) to save execution time, because the image is only built once and the container runs at least _k_ times. Typically, in the building phase the testing tool is cloned and built.
3.  **Creating the Docker container**: Based on the previously built Docker image the Docker container will be created by passing a (1) device serial number, (2) the additional parameters and (3) the other parameters (TODO wording and consistent naming of the different parameters):

    ```Bash
    docker create --net=host \
    -v ${ADB_PATH_HOST}:/usr/local/bin/adb ${DOCKER_IMAGE_TAG} \
    ${DEVICE_SERIAL_NUMBER} [ ${TESTING_TOOL_PARAMS} ] ${TEST_CONFIG_ADDITIONAL_PARAMS}
    ```

    TODO explain adb mounting and call convention
4.  **Copying resources into the container**: Afterwards all provided Android .apk files are copied into the container:

    ```Bash
    docker cp ${APK_FILE} ${DOCKER_CONTAINER_ID}:${DESTINATION_DOCKER_CONTAINER}
    ```

    Files with different file extension as `.apk` will be ignored.
5.  **Starting the Docker container**: The container will be started:
    
    ```Bash
    docker start -a ${DOCKER_CONTAINER_ID}
    ```
    
    Produced standard output and standard error from the running container will be communicated in real-time to the frontend, so the user can follow the execution in real-time (there is a maximum of total characters which are allowed to be sent to the frontend). Depending on _n_ the test runs are executed in parallel, obviously only _n_ container can run in parallel. A pending test run will be distributed the next available device. Failing test runs are repeated _r_ times in total.
6.  **Copying resources from the container**: When the container finishes, the content of the defined output directory will be copied to the host machine:
   
    ```Bash
    docker cp ${DOCKER_CONTAINER_ID}:${OUTPUT_DIR_IN_DOCKER_CONTAINER} ${DESTINATION_HOST}
    ```

7.  When all test runs finish, all results will be zipped and archived. The user can follow the execution status in real-time and sees, when the job finishes. The result is available as download.
8.  The Docker images and containers and results will be removed in a defined time interval to prevent consuming too much storage. Currently, the clean up process will be executed once a day and removes the data older than 9 days. In future this could be defined by parameters which could be passed on the command line interface if desired.

Step 3, 4, 5 and 6 will be executed between _k_ and _k + r_ times, depending on failed runs.
