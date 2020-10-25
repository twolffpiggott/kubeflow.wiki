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
* When uploading a pipeline on a Kubeflow server, python files are not accepted. The Kubeflow DSL compiler needs to be used to convert from the python script to the appropriate format.
   * This can be done via the CLI
   * Set up a Python 3.7* `venv`
   * `pip install kfp --upgrade`
   * The `dsl-compile` command should now be available through the CLI while the `venv` is activated
   * The most basic usage is pointing `dsl-compile` at a python file. e.g. `dsl-compile --py make_pipeline.py --output make_pipeline.tar.gz`
   * The `tar.gz` file can then be uploaded as a Kubeflow pipeline on the Kubeflow server
* Once-off or recurrent runs of pipelines can be created on the Kubeflow server.
* Jupyter notebooks can be used as an alternative method to construct pipelines end-to-end on an experimental basis.