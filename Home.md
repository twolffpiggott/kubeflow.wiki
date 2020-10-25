# Kubeflow wiki

## Rough notes

* Each step in a pipeline is a container
* Two components to a pipeline
   * Containers
   * File/manifest that defines the pipeline
* [ContainerOps](https://kubeflow-pipelines.readthedocs.io/en/latest/source/kfp.dsl.html#kfp.dsl.ContainerOp) can be used as the basic building blocks of a pipeline.
   * They can run from boilerplate Docker containers
   * In the container, execute a specific command with given arguments
* `ContainerOp`s can be chained with the output of previous `ContainerOps`. e.g. run a [ParallelFor](https://kubeflow-pipelines.readthedocs.io/en/latest/source/kfp.dsl.html#kfp.dsl.ParallelFor) loop over the output of a previous op.
* The [Kubeflow pipelines SDK](https://www.kubeflow.org/docs/pipelines/sdk/sdk-overview/) contains the [kfp.dsl](https://kubeflow-pipelines.readthedocs.io/en/latest/source/kfp.dsl.html) domain-specific language (DSL) module, that is used to define and interact with pipelines and components.
* Pipelines can be defined as functions decorated with `dsl.pipeline`.
   * Pipelines defined in this way can then be compiled via `kfp.compiler.Compiler` and rendered to a YAML manifest


