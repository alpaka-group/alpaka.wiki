Kernel functor requirements:

```C++
template<typename TAcc = alpaka::IAcc<>>    // Templated on the accelerator type.
struct MyFunctor :
    public TAcc                             // Inherits from the interfaced accelerator implementation.
{
    ALPAKA_FCT_HOST_ACC                     // Macro marking the function to be executable on alle accelerators.
    void operator()( ... )                  // The function / kernel to execute.
    { 
        ... 
    }
    
    // Class can have members but has to be std::is_trivially_copyable.
    // Classes must not have pointers or references to host memory!
};
```