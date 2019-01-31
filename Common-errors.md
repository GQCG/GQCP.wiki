## `Eigen3::Eigen` was not found

If you are getting the error

```
CMake Error at src/CMakeLists.txt:3 (add_executable):
  Target "dipole" links to target "Eigen3::Eigen" but the target was not
  found.  Perhaps a find_package() call is missing for an IMPORTED target, or
  an ALIAS target is missing?
```

this means that your CMake configuration does not have a `find_package(Eigen3 3.3.4 REQUIRED)` call.


## Pointer being freed was not allocated

If you are using gqcp in an external project and are getting the error

```
malloc: *** error for object 0x7fe7be701e40: pointer being freed was not allocated
malloc: *** set a breakpoint in malloc_error_break to debug
```

this most likely means that the library that was installed was compiled with `-march=native` and your external target is not. Try using the same compiler flags as specified in gqcp's CMake configuration. See issue [#77](https://github.com/GQCG/gqcp/issues/77) for extra clarification.





## `"NONE/share/libint/2.3.1/basis"` is not valid

If you are getting

```
libc++abi.dylib: terminating with uncaught exception of type std::runtime_error: BasisSet::data_path(): path "NONE/share/libint/2.3.1/basis" is not valid
```

this means that in your environment, the variable `LIBINT_DATA_PATH` is not set. Try adding the path to the libint basissets as the `LIBINT_DATA_PATH` environment variable. In a default installation of libint, this would mean you would have to

```
export LIBINT_DATA_PATH=/usr/local/libint/2.3.1/share/libint/2.3.1/basis
```