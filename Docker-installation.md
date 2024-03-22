Please follow the instructions you found [here](https://docs.docker.com/engine/install/ubuntu/).
Then continue the [Post-installation steps for Linux](https://docs.docker.com/engine/install/linux-postinstall/). The last chapter [Configure default logging driver](https://docs.docker.com/engine/install/linux-postinstall/#configure-default-logging-driver) isn't necessary.

After the installation, you need to login to the github registry in order to get the available packages.

``` docker login ghcr.io --username <github-username> ```

The used token needs the `read:packages`scope at least. If you want to upload packages your token needs `write:pakages`scope also.

