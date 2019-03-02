**How to Multiple Model**  
**https://github.com/opencv/open_model_zoo/tree/2018/demos/crossroad_camera_demo**

```
Each device's plugin should be initialized only once,
MYRIAD plugin would be failed when createting exec_net(plugin.load method)
Error: "RuntimeError: Can not init USB device: NC_DEVICE_NOT_FOUND"
```