h1. Converting Existing DAQModules to use OKS

Several changes have been made in the DAQModule API that developers of DAQModules must react to when updating their code to use OKS.

1. DAQModuleHelper.hpp is no longer used, references to it and the methods it provides should be removed
1. The `init` method has changed signature: `void init(const nlohmann::json& obj) override` -> `void init(std::shared_ptr<appfwk::ModuleConfiguration> mcfg) override;`