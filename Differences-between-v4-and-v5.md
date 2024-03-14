h1. Configuration

The driving feature of v5 is the OKS configuration system. This replaces the JSON and jsonnet-based configuration system with one based on the OKS system from ATLAS. This allows for more intelligence in configuration processing, including "SmartDaqApplications" which take module configurations and rules for generating connections and generate full application configurations.

The OKS repositories coredal, appdal, and oksconfgen replace the daqconf repositories. Jsonnet-based configuration generation is deprecated.

OKS stores configuration data in XML "schema" and "database" files. See [this page](https://dune-daq-sw.readthedocs.io/en/latest/packages/dal/) for more details.