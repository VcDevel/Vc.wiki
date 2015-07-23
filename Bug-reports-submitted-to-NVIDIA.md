## Compilation fails when using unnamed type template parameters in host code

### Metainformation
NVIDIA bug #1667662

Submission date: Jul 22, 2015

Status: Closed - fixed

The bugfix will be delivered with CUDA 7.5

### Summary
Compilation fails when using unnamed type template parameters in host code

### Description
Consider the minimal example in Duplication Steps. When compiling with nvcc, gcc 4.9 and the C++11 standard compilation will fail. Unfortunately I can not include the error log here as the bug tracker's spam filter will not allow me to submit the bug but it goes along the lines of '__T0 was not declared in this scope'.

When looking at the preprocessed files nvcc transformed the second struct constructor to instantiate the default constructor with the parameters T and __T0. __T0 is of course undefined and thus causes an error once gcc takes over.

This can be worked around by giving the unnamed type parameter a name.

### Duplication steps:
    template<class T, int>
    class A
    {
        A() = default;
        A(int) : A()
        {
        }
    };
    
    int main()
    {
        return 0;
    }

### CUDA Toolkit Details:
I am using CUDA Toolkit 7.0 as delivered by my distribution (Arch Linux):

cuda 7.0.28-2

### Operating System Details:
I am using Arch Linux on the x86_64 platform.

## Compilation fails on alias templates

### Metainformation
NVIDIA bug #1667660

Submission date: Jul 22, 2015

Status: Open - in progress

NVIDIA were able to reproduce the bug locally and to identify the root cause. The fix is currently being developed, they are aiming to deliver it with CUDA 7.5.

### Summary
Compilation fails on alias templates

### Description:
Consider the minimal example in Duplication Steps. When compiling with nvcc and gcc4.9 and the C++11 standard compilation will fail. Unfortunately I can not include the error log here as the bug tracker's spam filter will not allow me to submit the bug but it goes along the lines of 'template argument 1 is invalid'. When looking at the preprocessed files (passing the keep option) it seems that cudafe++ simply strips the template arguments from the alias and thus compilation fails.

This can be worked around by placing the using decltype directive in a struct and then modify the using tester directive to point to the struct member.

### Duplication steps
    #include <type_traits>
    #include <utility>
    
    template<typename F, typename A>
    std::true_type test(int bla);
    
    template<typename F, typename A>
    std::false_type test(...);
    
    template<typename F, typename A>
    using tester = decltype(test<F, A>(1));
    
    template<typename X, typename Y>
    typename
    std::enable_if<tester<X, Y>::value, Y>::type foo()
    {
        return 0;
    }
    
    int main()
    {
        return 0;
    }

### CUDA Toolkit Details
I am using CUDA Toolkit 7.0 as delivered by my distribution (Arch Linux):

cuda 7.0.28-2

### Operating System Details
I am using Arch Linux on the x86_64 platform.