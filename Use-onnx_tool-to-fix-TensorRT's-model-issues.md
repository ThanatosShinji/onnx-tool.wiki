1. 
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
