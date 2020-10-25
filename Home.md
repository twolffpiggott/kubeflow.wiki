# Kubeflow wiki

## Rough notes

* Each step in a pipeline is a container
* Two components to a pipeline
   * Containers
   * File/manifest that defines the pipeline
* [ContainerOps](https://kubeflow-pipelines.readthedocs.io/en/latest/source/kfp.dsl.html#kfp.dsl.ContainerOp) can be used as the basic building blocks of a pipeline.
   * They can run from boilerplate Docker containers
   * In the container, execute a specific command with given arguments

