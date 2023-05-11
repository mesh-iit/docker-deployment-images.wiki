## VS code conflicting with yarp network

`Vs code` has an Auto port forwarding feature that, if enabled, can give a lot of conflicts with yarp network, in particular when **attaching `Vs code` to a docker container**.

To disable this feature:

```
File
|-- Preferences
    |-- Settings
```

<p align="center">
<img src="https://user-images.githubusercontent.com/9716288/168297243-bafcfb75-e1e8-4c2e-a082-5f19119637df.png" width="1000">
</p>

_originally posted in https://github.com/robotology/yarp/discussions_
