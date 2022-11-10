# 1. 
```shell
[11/10/2022-20:33:00] [E] [TRT] ModelImporter.cpp:779: ERROR: builtin_op_importers.cpp:647 In function importConv:
[8] Assertion failed: inputs.at(2).is_weights() && "The bias tensor is required to be an initializer for the Conv operator."
```
```shell
[11/10/2022-22:33:27] [E] [TRT] ModelImporter.cpp:779: ERROR: builtin_op_importers.cpp:3608 In function importResize:
[8] Assertion failed: scales.is_weights() && "Resize scales must be an initializer!"
```

**Root cause:**  
pytorch to ONNX conversion created Identity layer for bias tensor.
like:  
![image](https://user-images.githubusercontent.com/108169286/201094648-fa86d7d6-a40e-471e-ac5a-f19d2d7be5e6.png)

![image](https://user-images.githubusercontent.com/108169286/201094760-5895fb80-158a-42b3-9880-6047131e06b8.png)
  
**Solution:**  
```shell
#onnx-tool version >=0.3.2
python -m onnx_tool -m rm_iden -i raw.onnx -o removed.onnx
```
  
**After:**  
![image](https://user-images.githubusercontent.com/108169286/201097124-5a6df5bc-3a07-4a47-9abb-7e3418c4c3bf.png)
![image](https://user-images.githubusercontent.com/108169286/201097236-3ceb90c0-6821-4286-bf24-c014f2e180dd.png)  
Now TensorRT can execute this onnx model.  
  
# 2.  
```shell
[11/10/2022-22:36:12] [E] Static model does not take explicit shapes since the shape of inference tensors will be determined by the model itself
```
```shell
[11/10/2022-22:37:52] [W] Dynamic dimensions required for input: input, but no shapes were provided. Automatically overriding shape to: 1x3x1x1
```
  
**Root cause:**  
![image](https://user-images.githubusercontent.com/108169286/201120423-a076ea01-e76a-40ab-aaac-05f1d0c0f902.png)  
ONNX model with fixed input shapes, like 1x3x128x128, you can't set the dynamic inputs with TensorRT. E.g.  
```shell
trtexec --onnx=fixed.onnx --minShapes=input:1x3x4x4 --optShapes=input:1x3x16x16 --maxShapes=input:1x3x128x128
```
![image](https://user-images.githubusercontent.com/108169286/201122967-e0b19587-4754-485b-ac1d-d2418b93d6a7.png)  
On the opposite side, you must set these shape ranges with a dynamic ONNX model. If you ignore the shape ranges, TensorRT will give you a warning about this, and set the dynamic part of input shapes to 1. Therefore, you can only infer this model with 1x3x1x1 as the input tensor's shape.  
  
**Solution:**  
```shell
#onnx-tool version >=0.3.2
python -m onnx_tool -m io_modify -i fixed.onnx -o dynamic.onnx -d input:1x3xhxw #from fixed input to dynamic input
python -m onnx_tool -m io_modify -i dynamic.onnx -o fixed.onnx -d input:1x3x128x128 #from dynamic input to fixed input
```
  
**After:**  
```shell
#onnx-tool version >=0.3.2
trtexec --onnx=fixed.onnx
trtexec --onnx=dynamic.onnx --minShapes=input:1x3x4x4 --optShapes=input:1x3x16x16 --maxShapes=input:1x3x128x128
```
 