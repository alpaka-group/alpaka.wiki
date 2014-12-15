The following tables list the functions available in the [CUDA Runtime API](http://docs.nvidia.com/cuda/cuda-runtime-api/modules.html#modules) and their equivalent alpaka functions:

*Device Management*

|CUDA|alpaka|
|---|---|
|cudaChooseDevice|-|
|cudaDeviceGetByPCIBusId|-|
|cudaDeviceGetAttribute|-|
|cudaDeviceGetCacheConfig|-|
|cudaDeviceGetLimit|-|
|cudaDeviceGetPCIBusId|-|
|cudaDeviceGetSharedMemConfig|-|
|cudaDeviceGetStreamPriorityRange|-|
|cudaDeviceReset|-|
|cudaDeviceSetCacheConfig|-|
|cudaDeviceSetLimit|-|
|cudaDeviceSetSharedMemConfig|-|
|cudaDeviceSynchronize|TODO|
|cudaGetDevice|<ul><li>alpaka::device::Device< TAcc > alpaka::device::DeviceManager< TAcc >::getCurrentDevice()</li><li>alpaka::device::Device< TAcc > alpaka::device::DeviceManager< TAcc >::getDeviceByIndex(std::size_t uiIndex)</li></ul>|
|cudaGetDeviceCount|std::size_t alpaka::device::DeviceManager< TAcc >::getDeviceCount()|
|cudaGetDeviceProperties|alpaka::device::DeviceProperties alpaka::device::Device< TAcc >::getProperties() *NOTE: not all properties available*|
|cudaIpcCloseMemHandle|-|
|cudaIpcGetEventHandle|-|
|cudaIpcGetMemHandle|-|
|cudaIpcOpenEventHandle|-|
|cudaIpcOpenMemHandle|-|
|cudaSetDevice|void alpaka::device::DeviceManager<TAcc>::setCurrentDevice(alpaka::device::Device<TAcc> device)|
|cudaSetDeviceFlags|-|
|cudaSetValidDevices|-|

*Stream Management*

|CUDA|alpaka|
|---|---|
|cudaStreamAddCallback|-|
|cudaStreamAttachMemAsync|-|
|cudaStreamCreate|TODO|
|cudaStreamCreateWithFlags|TODO|
|cudaStreamCreateWithPriority|TODO|
|cudaStreamDestroy|TODO|
|cudaStreamGetFlags|-|
|cudaStreamGetPriority|TODO|
|cudaStreamQuery|-|
|cudaStreamSynchronize|TODO|
|cudaStreamWaitEvent|TODO|

*Event Management*

|CUDA|alpaka|
|---|---|
|cudaEventCreate|alpaka::event::Event< TAcc >::Event();|
|cudaEventCreateWithFlags|-|
|cudaEventDestroy|alpaka::event::Event< TAcc >::~Event()|
|cudaEventElapsedTime|-|
|cudaEventQuery|bool alpaka::event::eventTest(alpaka::event::Event< TAcc >)|
|cudaEventRecord|void alpaka::event::eventEnqueue(alpaka::event::Event< TAcc >)|
|cudaEventSynchronize|void alpaka::event::eventWait(alpaka::event::Event< TAcc >)|

*Execution Control*

|CUDA|alpaka|
|---|---|
|cudaConfigureCall|<ul><li>alpaka::createKernelExecutor<TAcc, TKernel>()(alpaka::WorkExtent)</li><li>alpaka::BlockSharedExternMemSizeBytes< TKernel< TAcc > >::getBlockSharedExternMemSizeBytes<...>(...)</li></ul>|
|cudaFuncGetAttributes|-|
|cudaFuncSetCacheConfig|-|
|cudaFuncSetSharedMemConfig|-|
|cudaLaunch|alpaka::createKernelExecutor<TAcc, TKernel>()(alpaka::WorkExtent)(...)|
|cudaSetDoubleForDevice|-|
|cudaSetDoubleForHost|-|
|cudaSetupArgument|-|

*Occupancy*

|CUDA|alpaka|
|---|---|
|cudaOccupancyMaxActiveBlocksPerMultiprocessor|-|

*Memory Management*

|CUDA|alpaka|
|---|---|
|cudaArrayGetInfo|-|
|cudaFree|*automatic memory managemt with reference counted memory handles*|
|cudaFreeArray|-|
|cudaFreeHost|delete|
|cudaFreeMipmappedArray|-|
|cudaGetMipmappedArrayLevel|-|
|cudaGetSymbolAddress|-|
|cudaGetSymbolSize|-|
|cudaHostAlloc|new|
|cudaHostGetDevicePointer|-|
|cudaHostGetFlags|-|
|cudaHostRegister|-|
|cudaHostUnregister|-|
|cudaMalloc|alpaka::memory::memAlloc<TMemorySpace, T>(std::size_t uiSizeBytes)|
|cudaMalloc3D|TODO|
|cudaMalloc3DArray|TODO|
|cudaMallocArray|-|
|cudaMallocHost|new|
|cudaMallocManaged|TODO|
|cudaMallocMipmappedArray|-|
|cudaMallocPitch|TODO|
|cudaMemGetInfo|TODO|
|cudaMemcpy|alpaka::memory::memCopy<TMemorySpaceDst, TMemorySpaceSrc>(void * pDst, void * pSrc, std::size_t uiSizeBytes)|
|cudaMemcpy2D|TODO|
|cudaMemcpy2DArrayToArray|TODO|
|cudaMemcpy2DAsync|TODO|
|cudaMemcpy2DFromArray|TODO|
|cudaMemcpy2DFromArrayAsync|TODO|
|cudaMemcpy2DToArray|TODO|
|cudaMemcpy2DToArrayAsync|TODO|
|cudaMemcpy3D|TODO|
|cudaMemcpy3DAsync|TODO|
|cudaMemcpy3DPeer|TODO|
|cudaMemcpy3DPeerAsync|TODO|
|cudaMemcpyArrayToArray|TODO|
|cudaMemcpyAsync|TODO|
|cudaMemcpyFromArray|TODO|
|cudaMemcpyFromArrayAsync|TODO|
|cudaMemcpyFromSymbol|TODO|
|cudaMemcpyFromSymbolAsync|TODO|
|cudaMemcpyPeer|TODO|
|cudaMemcpyPeerAsync|TODO|
|cudaMemcpyToArray|TODO|
|cudaMemcpyToArrayAsync|TODO|
|cudaMemcpyToSymbol|TODO|
|cudaMemcpyToSymbolAsync|TODO|
|cudaMemset|alpaka::memory::memCopy<TMemorySpace>(void * pDst, int iValue, std::size_t uiSizeBytes)|
|cudaMemset2D|TODO|
|cudaMemset2DAsync|TODO|
|cudaMemset3D|TODO|
|cudaMemset3DAsync|TODO|
|cudaMemsetAsync|TODO|
|make_cudaExtent|-|
|make_cudaPitchedPtr|-|

*Unified Addressing*

|CUDA|alpaka|
|---|---|
|cudaPointerGetAttributes|-|

*Peer Device Memory Access*

|CUDA|alpaka|
|---|---|
|cudaDeviceCanAccessPeer|-|
|cudaDeviceDisablePeerAccess|-|
|cudaDeviceEnablePeerAccess|-|

**OpenGL, DirectX, VDPAU, Graphics Interoperability**

*not available*

**Texture/Surface Reference/Object Management**

*not available*

**Version Management**

*not available*