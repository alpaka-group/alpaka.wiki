Nearly all CUDA functionality can be directly mapped to alpaka function calls.
A major difference is that CUDA requires the block and grid sizes to be given in (x, y, z) order. Alpaka uses the mathematical C/C++ array indexing scheme [z][y][x]. Dimension 0 in this case is z, dimensions 2 is x.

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
|cudaGetDevice|<ul><li>alpaka::dev::GetDeviceT< TAcc > alpaka::dev::GetDevManT< TAcc >::getCurrentDevice()</li><li>alpaka::dev::GetDeviceT< TAcc > alpaka::dev::GetDevManT< TAcc >::getDeviceByIndex(std::size_t uiIndex)</li></ul>|
|cudaGetDeviceCount|std::size_t alpaka::dev::GetDevManT< TAcc >::getDeviceCount()|
|cudaGetDeviceProperties|alpaka::dev::DevProps alpaka::dev::getProps(device) *NOTE: not all properties available*|
|cudaIpcCloseMemHandle|-|
|cudaIpcGetEventHandle|-|
|cudaIpcGetMemHandle|-|
|cudaIpcOpenEventHandle|-|
|cudaIpcOpenMemHandle|-|
|cudaSetDevice|void alpaka::device::DevMan<TAcc>::setCurrentDevice(alpaka::device::Device<TAcc> device)|
|cudaSetDeviceFlags|-|
|cudaSetValidDevices|-|

*Stream Management*

|CUDA|alpaka|
|---|---|
|cudaStreamAddCallback|-|
|cudaStreamAttachMemAsync|-|
|cudaStreamCreate|alpaka::stream::GetStreamT< TAcc > stream;|
|cudaStreamCreateWithFlags|-|
|cudaStreamCreateWithPriority|-|
|cudaStreamDestroy|Destructor|
|cudaStreamGetFlags|-|
|cudaStreamGetPriority|-|
|cudaStreamQuery|bool alpaka::stream::test(stream)|
|cudaStreamSynchronize|void alpaka::wait::wait(stream)|
|cudaStreamWaitEvent|void alpaka::wait::wait(stream, event)|

*Event Management*

|CUDA|alpaka|
|---|---|
|cudaEventCreate|alpaka::event::GetEventT< TAcc > event;|
|cudaEventCreateWithFlags|-|
|cudaEventDestroy|Destructor|
|cudaEventElapsedTime|-|
|cudaEventQuery|bool alpaka::event::test(event)|
|cudaEventRecord|void alpaka::event::enqueue(event)|
|cudaEventSynchronize|void alpaka::wait::wait(event)|

*Memory Management*

|CUDA|alpaka|
|---|---|
|cudaArrayGetInfo|-|
|cudaFree|*automatic memory management with reference counted memory handles*|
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
|cudaMalloc|alpaka::mem::alloc<TElement, TMemSpace>(extents1D)|
|cudaMalloc3D|alpaka::mem::alloc<TElement, TMemSpace>(extents3D)|
|cudaMalloc3DArray|TODO|
|cudaMallocArray|-|
|cudaMallocHost|alpaka::mem::alloc<TElement, alpaka::mem::MemSpaceHost>(extents) *1D, 2D, 3D suppoorted!*|
|cudaMallocManaged|TODO|
|cudaMallocMipmappedArray|-|
|cudaMallocPitch|alpaka::mem::alloc<TElement, TMemSpace>(extents2D)|
|cudaMemGetInfo|TODO|
|cudaMemcpy|alpaka::mem::copy(memBufDst, memBufSrc, extents1D)|
|cudaMemcpy2D|alpaka::mem::copy(memBufDst, memBufSrc, extents2D)|
|cudaMemcpy2DArrayToArray|TODO|
|cudaMemcpy2DAsync|alpaka::mem::copy(memBufDst, memBufSrc, extents2D, stream)|
|cudaMemcpy2DFromArray|TODO|
|cudaMemcpy2DFromArrayAsync|TODO|
|cudaMemcpy2DToArray|TODO|
|cudaMemcpy2DToArrayAsync|TODO|
|cudaMemcpy3D|alpaka::mem::copy(memBufDst, memBufSrc, extents3D)|
|cudaMemcpy3DAsync|alpaka::mem::copy(memBufDst, memBufSrc, extents3D, stream)|
|cudaMemcpy3DPeer|TODO|
|cudaMemcpy3DPeerAsync|TODO|
|cudaMemcpyArrayToArray|TODO|
|cudaMemcpyAsync|alpaka::mem::copy(memBufDst, memBufSrc, extents1D, stream)|
|cudaMemcpyFromArray|TODO|
|cudaMemcpyFromArrayAsync|TODO|
|cudaMemcpyFromSymbol|-|
|cudaMemcpyFromSymbolAsync|-|
|cudaMemcpyPeer|TODO|
|cudaMemcpyPeerAsync|TODO|
|cudaMemcpyToArray|TODO|
|cudaMemcpyToArrayAsync|TODO|
|cudaMemcpyToSymbol|-|
|cudaMemcpyToSymbolAsync|-|
|cudaMemset|alpaka::mem::set(memBufDst, std::uint8_t byte, extents1D)|
|cudaMemset2D|alpaka::mem::set(memBufDst, std::uint8_t byte, extents2D)|
|cudaMemset2DAsync|alpaka::mem::set(memBufDst, std::uint8_t byte, extents2D, stream)|
|cudaMemset3D|alpaka::mem::set(memBufDst, std::uint8_t byte, extents3D)|
|cudaMemset3DAsync|alpaka::mem::set(memBufDst, std::uint8_t byte, extents3D, stream)|
|cudaMemsetAsync|alpaka::mem::set(memBufDst, std::uint8_t byte, extents1D, stream)|
|make_cudaExtent|alpaka::extent::BasicExtent<alpaka::dim::Dim<N>>|
|make_cudaPitchedPtr|-|



Not accessible but hidden in the kernel interface
===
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