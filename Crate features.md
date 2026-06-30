The features `output` and `row-major` have already been discussed in the above sections. The feature doc-images is just for documentation purposes and should not be enabled by the end user.

The feature `serde` adds Serialize and Deserialize implementations to pretty much every struct and enum in the library, allowing you to for example save a Context to json or some other format.

The feature `parallelism` adds multithreading to the equation solver, drastically speeding up solve times.

Note that if you do not enable the features `output` or `serde` the library will not use any external dependencies.
