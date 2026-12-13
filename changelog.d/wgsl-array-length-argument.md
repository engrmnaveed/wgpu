+++
category = "bug-fixes"
area = "naga"
+++

Report a WGSL error that shows the argument type when `arrayLength` is not given a pointer to a runtime-sized array, such as `arrayLength(buf)` instead of `arrayLength(&buf)`.
