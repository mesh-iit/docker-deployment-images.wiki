## Available images
All available images are listed in the following table. They are built starting from the latest Ubuntu release.
| image                          | Content                                                                                          | Docker file |
|:------------------------------:|:------------------------------------------------------------------------------------------------:|:------------------------------:|
| `Superbuild`                     | Contains the `superbuild` compiled with the default profile      | [Dockerfile](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/dockerfile_images/basic/superbuild/Dockerfile) |
| `Superbuild-icub-head`           | Contains the `superbuild` compiled with the [`icub-head`](https://github.com/robotology/robotology-superbuild/blob/master/doc/cmake-options.md#icub-head)  profile |  [Dockerfile](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/dockerfile_images/basic/superbuild-icubhead/Dockerfile) |
| `Superbuild-icub-head-withuser`  | as `Superbuild-icub-head`, but the `icub-user` is defined in order to facilitate the copy to/from the host solving file permission issues   |  [Dockerfile](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/dockerfile_images/basic/superbuild-icubhead-withuser/Dockerfile) |
| `Superbuild-icubtest`           | Contains the `superbuild` compiled with [robot-testing option](https://github.com/robotology/robotology-superbuild/blob/master/doc/cmake-options.md#robot-testing) enabled  |  [Dockerfile](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/dockerfile_images/basic/superbuild-icubtest/Dockerfile) |
| `Superbuild - ros2`                     | Contains the `superbuild` compiled with the default profile + ros2  |  [Dockerfile](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/dockerfile_images/basic/superbuild-ros2/Dockerfile) |






## Naming convention for docker images 

We store our docker images on [GitHub Registry](https://github.com/orgs/icub-tech-iit/packages?repo_name=docker-deployment-images).

the available docker images are based on **`robotology-superbuild`**;



The naming convention we adopted for these images follows this structure:

| `robotology-superbuild` version  | `robotology-superbuild` project tag            | image type            | final image name    |
|:------------------------------:|:------------------------------------------------:|:-------------------:  |:-------------------:|
| `master`                        | `stable`                                        | `sources`           | `master-stable_sources` | 
| `master`                        | `unstable`                                        | `sources`           | `master-unstable_sources` | 
| `vYYYY.MM.b`                    |  `custom`                                         | `sources`           | `vYYYY.MM.b_sources` | 
| `master`                        | `stable`                                        | `binaries`           | `master-stable_binaries` | 
| `master`                        | `unstable`                                        | `binaries`           | `master-unstable_binaries` | 
| `vYYYY.MM.b`                    |  `custom`                                         | `binaries`           | `vYYYY.MM.b_binaries` | 

where:
- `robotology-superbuild` version can be either `master` or a [released](https://github.com/robotology/robotology-superbuild#releases) one;
- `robotology-superbuild` [project tag](https://github.com/robotology/robotology-superbuild/blob/master/doc/change-project-tags.md) can be:
  - `Stable` if stable branches are used for the robotology projects;
  - `Unstable` if development branches are used for the robotology projects;
  - `Custom` if custom `yml` files are used specifying the tags of the robotology projects. For **released versions** of superbuild, we always use **custom**, since releases come with their own yml files, which can be found [here](https://github.com/robotology/robotology-superbuild/tree/master/releases). To avoid confusion in the users, we don't show the custom tag in the image name.
- image type can be:
  - `sources`: image used for development, where we keep the project repositories;
  - `binaries`: image used for production, built starting from sources, but only copying required libraries, binaries etc. from it and thus lighter. 

_Side note: the image names use lower case for project tags (e.g. stable instead of Stable) because docker does not allow upper case letters in the repository name_

## Automatic build pipeline

The build of our docker images is handled through the [onCodeChanges](../blob/master/.github/workflows/onCodeChanges.yml) GA action and is triggered in the following conditions:

- a change in the `dockerfile_images/basic` folder triggers the build of the changed image and its related children, as defined in the `conf_build.ini`, with the `master` version;
- `cron_trigger`: This trigger is sent by the workflow [`devel`](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/.github/workflows/devel.yml) action that is activated automatically once per two weeks. This trigger will build all the images with the `master` version. This ensures that the `master` images are kept reasonably up to date with the changes to the different repositories involved. The payload of this trigger includes the list of all the basic images.
- robotology-superbuild release event **currently not available**. when there is a superbuild release, `robotology-superbuild` sends a [`release_trigger`](https://github.com/robotology/robotology-superbuild/blob/2a2853944a05d6eefedbc23f397065c70f948093/.github/workflows/icubTechIIT_code.yml#L32) event to this repo, with a client payload including the release version. Upon this trigger, the workflow compiles and publishes the images with the name of revision.


  

The [`onCodeChanges`](../blob/master/.github/workflows/onCodeChanges.yml) action consists of 4 jobs:
- a first job checks the images to be built and the related children, defining the `strategy` for the subsequent jobs (`matrix`, `versions`, etc...);
- two jobs build images that depend on `robotology-superbuild` and on custom images. These jobs can spawn multiple instances that are executed in parallel, based on the `strategy` defined above, as long as there are `runners` available;
- a final job, triggered after all the previous jobs are finished, checks the **children** and sends a repository dispatch back into this repo, triggering the build of all **children** images. The trigger depends on the original trigger: if the action was triggered by a `repository_trigger`, then it will use the same trigger for the children; if, on the other hand, it was triggered by any other trigger (e.g.:`push`, `cron_trigger`, etc.), it will send a `cron_trigger` to trigger the children. This is done to ensure the same versions are built, that is, we build the `release` children after the `release` parents, and the same for `master`.

An example can be seen in the following image:

![onCodeChanges](https://user-images.githubusercontent.com/9463167/157432703-03a3ed46-ee97-4f57-8d11-569255460e41.PNG)

The list of the workflows can be seen in the repo under the [`Actions` tab](https://github.com/icub-tech-iit/docker-deployment-images/actions). To filter out the workflow launched by `onCodeChanges`, click on the left on [`onCodeChanges`](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/.github/workflows/onCodeChanges.yml).




# CI

This repo is equiped with GA to check the PR before marging them.

If a PR chenges a docker file in `dockerfile_images/basic` the workflow [pr-validation](https://github.com/icub-tech-iit/docker-deployment-images/blob/master/.github/workflows/pr-validation.yaml) check if there any error. If it doesn't fail, then the PR can be merged.

