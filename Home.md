Welcome to XunanKab Artificial Intelligence Wiki!

# Validation

- [0](https://www.pugetsystems.com/labs/hpc/Build-TensorFlow-CPU-with-MKL-and-Anaconda-Python-3-6-using-a-Docker-Container-1133/)
- [1](https://software.intel.com/en-us/articles/intel-optimization-for-tensorflow-installation-guide)
- [2](https://github.com/fpgadeveloper/pynq-ncs-yolo)
- [3](https://azuremarketplace.microsoft.com/en-us/marketplace/apps/intel-bigdl.inteldsvm)

```sh
root@c82e58c5f12c:/# python
Python 2.7.12 (default, Nov 12 2018, 14:36:49) 
[GCC 5.4.0 20160609] on linux2
Type "help", "copyright", "credits" or "license" for more information.
>>> import tensorflow as tf
>>> import time
>>> tf.set_random_seed(42)
>>> A = tf.random_normal([10000,10000])
>>> B = tf.random_normal([10000,10000])
>>> def checkMM():
...     start_time = time.time()
...     with tf.Session() as sess:
...             print( sess.run( tf.reduce_sum(tf.matmul(A,B)) ) )
...     print(" took {} seconds".format(time.time() - start_time) )
... 
>>> checkMM()
2019-03-26 07:35:56.777677: I tensorflow/core/platform/cpu_feature_guard.cc:141] Your CPU supports instructions that this TensorFlow binary was not compiled to use: AVX2 FMA
2019-03-26 07:35:56.781310: I tensorflow/core/platform/profile_utils/cpu_utils.cc:94] CPU Frequency: 3792000000 Hz
2019-03-26 07:35:56.781684: I tensorflow/compiler/xla/service/service.cc:150] XLA service 0x444b9f0 executing computations on platform Host. Devices:
2019-03-26 07:35:56.781703: I tensorflow/compiler/xla/service/service.cc:158]   StreamExecutor device (0): <undefined>, <undefined>
2019-03-26 07:35:56.784144: I tensorflow/core/common_runtime/process_util.cc:71] Creating new thread pool with default inter op setting: 2. Tune using inter_op_parallelism_threads for best performance.
-873836.8
 took 9.2707760334 seconds
>>> 
```

```sh
$ python -c "import tensorflow; print(tensorflow.pywrap_tensorflow.IsMklEnabled()"
```