# 1. Python API Reference
https://software.intel.com/en-us/articles/OpenVINO-InferEngine#inpage-nav-12  
https://software.intel.com/en-us/articles/transitioning-from-intel-movidius-neural-compute-sdk-to-openvino-toolkit#inpage-nav-9  

## 1.1 Multi Stick
https://software.intel.com/en-us/forums/computer-vision/topic/798625

## 1.2 Python + MultiStick
```python
plugin = IEPlugin(device = "MYRIAD")
plugin.set_config({"KEY_VPU_FORCE_RESET"： "NO"})
```
↓
```python
plugin = IEPlugin(device = "MYRIAD")
plugin.set_config({"VPU_FORCE_RESET": "NO"})
```