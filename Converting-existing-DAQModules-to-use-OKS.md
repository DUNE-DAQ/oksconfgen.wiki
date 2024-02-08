h1. Converting Existing DAQModules to use OKS

Several changes have been made in the DAQModule API that developers of DAQModules must react to when updating their code to use OKS.

1. DAQModuleHelper.hpp is no longer used, references to it and the methods it provides should be removed
   * Most connections are present in the DAQModule configuration object, sorted by inputs and outputs
1. The `init` method has changed signature: `void init(const nlohmann::json& obj) override` -> `void init(std::shared_ptr<appfwk::ModuleConfiguration> mcfg) override;`
1. Change `init` implmentations to get configuration objects from the ModuleConfiguration
1. Make sure that appropriate configuration objects are stored for later retrieval (e.g. in `do_conf`)
1. Remove any JSON-based configuration from do_conf or similar functions