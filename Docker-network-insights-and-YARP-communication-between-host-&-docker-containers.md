# On Ubuntu

The following tests, performed on Ubuntu, help to understand how to use the `--network host` option when running a Docker container.

The rows rapresent where `yarpserver` has been launched, if the `yarp configuration` has been shared when launching the container and if the `--network host` option has been used. 

|     TESTS ON UBUNTU     | TEST1 | TEST2 | TEST3 | TEST4 | TEST5 | TEST6|
|:---------------:|-------|-------|-------|-------|-------|-------|
| yarpserver  on the **cont**  |   X | X    |  X     |       |    |  |
| yarpserver  on the **host**  |       |       |       |    X   | X | X |
| share yarp conf |   X   |   X   |       |   X   |  |  X |
| `--network host`  |   X   |       |       |       |  | X |
| RESULT          |    :wink:    |  :worried:   |  :wink:     |   :wink:    | :wink: | :wink: |
| Notes           |  `yarpserver` inside the container runs on the host network |  If `yarpserver` inside the container uses the Docker network, `--network host` is not needed; if `yarpserver` runs on the host network, the `--network host` is needed in order for the host to reach `yarpserver`   |  `yarpserver` must run on the **Docker network** and the `yarp.conf` on the host needs to be updated with the Docker network    | `yarp.conf` on the host needs to be updated with the host network. `--network host` is **not mandatory**: if you **don't use it**, the network used by the container will be the `Docker` one (i.e. if you open a `read` port from the container it will be opened on the **Docker network**); if you **use it**, any yarp service launched inside the container will run on the **host network**. |  Inside the container you have to create the `yarp.conf` file with the host network, but, if you don't use `--network host`, the network used by the container will be the `Docker` one  | The network used by the container will be the **host network**|

Therefore:
the `--network host` option is used to:
- make the host communicate with the Docker container, if `yarpserver` is launched from the container on the host network
- make the Docker container use the same network of the host, if `yarpserver` is launched from the host

# On Windows

|     TESTS ON UBUNTU     | TEST1 | TEST2 | TEST3 |
|:---------------:|-------|-------|-------|
| yarpserver  on the **cont**  |   |  X   |   X  |        
| yarpserver  on the **host**  |    X   |       |       |     
| share yarp conf |  X   |   X  |       |     
| RESULT          |    :worried:*    |   :worried:**  |   :worried:***  | 

As you can see, the `--network host` row is not present, since not supported by Windows (see [here](https://docs.docker.com/network/network-tutorial-host/) for details).

*: in this case, both the commands `yarp detect` and `yarp name list` run from a container work, but there is no communication between two ports ( `yarp write` from the host and `yarp read` from a container don't work)

**: in this case, the `yarp detect` command from another container doesn't work). Therefore, is not possible to communicate between containers in this particular case.

***: in this case:
   - `yarp detect` and `yarp name list` commands do not work from the host
   - `yarp detect` and `yarp name list` from another container work, and it is even possible to read anything from the container where `yarp server` is running.

Therefore: on Windows, it is not possible to make the host and Docker containers communicate, but it is possible to make Docker containers communicate, without sharing the yarp configuration.