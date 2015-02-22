Kernel functor requirements:

```C++
template<
    typename TAcc = alpaka::IAcc<>>    // Templated on the accelerator type.
struct MyFunctor         
{
    ALPAKA_FCT_ACC                          // Macro marking the function to be executable on alle accelerators.
    void operator()(                        // The function / kernel to execute.
        TAcc const & acc,                   // The interfaced accelerator implementation.
        ... ) const                  
    {
        ... 
    }
    
    // Class can have members but has to be std::is_trivially_copyable.
    // Classes must not have pointers or references to host memory!
};
```