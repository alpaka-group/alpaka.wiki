Accelerator implementations:

**Kernel intern**

|alpaka|Serial|std::thread|Boost.Fiber|OpenMP 2.0|OpenMP 4.0|CUDA 7.0|
|---|---|---|---|---|---|---|
|Devices|Host Core|Host Cores|Host Core|Host Cores|Host Cores|NVIDIA GPUs|
|Lib/API|n/a|std::thread|boost::fibers::fiber|OpenMP 2.0|OpenMP 4.0|CUDA 7.0|
|Kernel execution|n/a|std::thread(kernel)|boost::fibers::fiber(kernel)|omp_set_dynamic(0), #pragma omp parallel num_threads(iNumKernelsInBlock)|#pragma omp target, #pragma omp teams num_teams(...) thread_limit(...), #pragma omp distribute, #pragma omp parallel num_threads(...)|cudaConfigureCall, cudaSetupArgument, cudaLaunch|
|Execution strategy grid-blocks|sequential|sequential|sequential|sequential|undefined|undefined|
|Execution strategy block-kernels|sequential|preemptive multitasking|cooperative multithreading|preemptive multitasking|preemptive multitasking|lock-step within warps|
|getIdx|n/a|*block-kernel*: mapping of std::this_thread::get_id() *grid-block*: member variable|*block-kernel*: mapping of std::this_fiber::get_id() *grid-block*: member variable|*block-kernel*: omp_get_thread_num() to 3D index mapping *grid-block*: member variable|*block-kernel*: omp_get_thread_num() to 3D index mapping *grid-block*: member variable|threadIdx, blockIdx|
|getExtent|member variables|member variables|member variables|member variables|member variables|gridDim, blockDim|
|getBlockSharedExternMem|allocated in memory prior to kernel execution|allocated in memory prior to kernel execution|allocated in memory prior to kernel execution|allocated in memory prior to kernel execution|allocated in memory prior to kernel execution|\__shared__|
|allocBlockSharedMem|master thread allocates|syncBlockKernels -> master thread allocates -> syncBlockKernels|syncBlockKernels -> master thread allocates -> syncBlockKernels|syncBlockKernels -> master thread allocates -> syncBlockKernels|syncBlockKernels -> master thread allocates -> syncBlockKernels|\__shared__|
|syncBlockKernels|n/a|barrier|barrier|#pragma omp barrier|#pragma omp barrier|__syncthreads|
|atomicOp|n/a|std::lock_guard< std::mutex >|n/a|#pragma omp critical|#pragma omp critical|atomicXXX|
|ALPAKA_FCT_HOST_ACC, ALPAKA_FCT_ACC, ALPAKA_FCT_HOST|inline|inline|inline|inline|inline|\__device__, \__host__, \__forceinline__|


**Kernel extern**

|alpaka|Serial|std::thread|Boost.Fiber|OpenMP 2.0|OpenMP 4.0|CUDA 7.0|
|---|---|---|---|---|---|---|
|Events|n/a (synchronous)|n/a (synchronous)|n/a (synchronous)|n/a (synchronous)|n/a (synchronous)|cudaEventCreateWithFlags, cudaEventDestroy, cudaEventRecord, cudaEventSynchronize, cudaEventQuery|
|Memory|new , delete[], std::memcpy, std::memset|new , delete[], std::memcpy, std::memset|new , delete[], std::memcpy, std::memset|new , delete[], std::memcpy, std::memset|new , delete[], std::memcpy, std::memset|cudaMalloc, cudaFree, cudaMemcpy, cudaMemset, cudaHostRegister, cudaHostUnregister|
|Device-params|n/a|std::thread::hardware_concurrency()|n/a|::omp_get_max_threads()|::omp_get_thread_limit()|cudaGetDeviceCount, cudaGetDevice, cudaGetDeviceProperties|
|Alignment|c++11 alignas|c++11 alignas|c++11 alignas|c++11 alignas|c++11 alignas|c++11 alignas|