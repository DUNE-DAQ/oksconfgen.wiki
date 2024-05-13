## Set up the release area

```
  source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
  setup_dbt latest
  dbt-create -q fddaq-v5.0.0-a9 fddaq-v5.0.0-a9
  cd fddaq-v5.0.0-a9
  source env.sh
```
If you want to modify the test configurations from the appdal package, you will need to clone that in your sourcecode directory
```
  cd sourcecode
  git clone https://github.com/DUNE-DAQ/appdal.git -b develop
  cd ..
  dbt-workarea-env
```
You must have an rte script created for nanorc (or drunc). The dbt-build command will create this for you even if you haven't cloned any packages into your sourcecode directory
```
dbt-build
```

## Running the `test-session` example configuration from `appdal`

1. We still need a configuration "boot.json" file to instantiate applications in NanoRC. Create a configuration directory (e.g. `test_config`) and create a link to the sample boot.json:

   ```
   mkdir test_config && cd test_config
   if [ -f ../sourcecode/appdal/test/boot.json ];then
     ln -s ../sourcecode/appdal/test/boot.json
   elif [ -f $DBT_AREA_ROOT/sourcecode/appdal/test/boot.json ];then
     ln -s $DBT_AREA_ROOT/sourcecode/appdal/test/boot.json
   else
     wget https://github.com/DUNE-DAQ/appdal/raw/develop/test/boot.json
   fi
   cd ..
   ```

   A few notes on the sample file:  
   * Since this is a pre-generated boot.json, it defaults to starting the Connectivity Service on port 15000.  
   * This configuration starts the ru-01, df-01, df-02, df-03, dfo-01, tp-stream-writer, hsi-to-tc-app, hsi-01, tc-maker-1 and mlt apps defined in the OKS database
   * The OKS "database" which contains the rest of the configuration information is read from the release or your local install directory. If you have checked out the appdal package the source files are in `sourcecode/appdal/test/config` and will be installed by a dbt-build.

1. `nanorc --partition-number <num> <config name> test-session boot conf wait 10 start_run <run number> wait 60 stop_run scrap terminate`
   * e.g. `nanorc --partition-number 2 test_config test-session boot conf wait 10 start_run 111 wait 60 stop_run scrap terminate`
   * or, you can simply invoke `nanorc --partition-number 2 test_config test-session` by itself and input the commands individually
   * Note that the session name "test-session" refers to the name of the Session object in the OKS configuration database. It is not just an arbitrary string as it was when using daqconf / JSON.

### The `test-session` Example Configuration (And setting up your own)

* The current example configuration is here: https://github.com/DUNE-DAQ/appdal/blob/develop/test/config/test-session.data.xml
* It consists of several files in both appdal/test/config (configuration-specific) and appdal/config/appdal (somewhat more generic)
  1. `test-session.data.xml` is the main entry point for this configuration; it includes the other data files and defines the high-level objects like the Session, the DetectorConfig, and some of the Service entries.
  1. `hosts.data.xml` defines the hosts and processing resources
  1. `dummy-readoutmap.data.xml` defines the "front ends" present in the configuration
  1. `ru-segment.data.xml` defines the readout applications (ru-01, ru-02, ru-03)
  1. `df-segment.data.xml` defines the dataflow applications (df-01, df-02, df-03 and dfo-01) and their module configurations _except_
  1. `trigger-segment.data.xml` defines the trigger applications (tc-maker-1, mlt and hsi-to-tc-app) and its module configurations
  1. `data-store-params.data.xml` defines the output file configuration for the dataflow apps
  1. `fsm.data.xml` defines the state machine and the supported transition commands
  1. `connections.data.xml` defines the Network and Queue connection rules used to generate appropriate endpoints in the SmartDaqApplications
  1. `moduleconfs.data.xml` contains DAQ Module configuration objects for readout, dataflow, and trigger
* These files are placed in the `install/appdal/share/test/config` directory upon build (via the `daq_install()` CMake command, based on their location in `appdal/test/config`), where OKS can find them

### Running with CRP4 as example with real hardware
 1. Log into the EHN1 DAQ cluster and set up the release as above.
 1. Make a directory for the config and copy the test/test-crp4/boot.json from the appdal package or download it from github.
   ```
   mkdir test-crp4
   cd test-crp4
   source ~np04daq/bin/web_proxy.sh
   wget https://github.com/DUNE-DAQ/appdal/raw/develop/test/test-crp4/boot.json
   source ~np04daq/bin/web_proxy.sh -u
   cd ..
  ```
 3. Launch nanorc using the command: `nanorc ./test-crp4 crp4-oks-session`
 1. You will be able to look at monitoring metrics and errors using grafana (v5 dashboards).

### Running the `listrev` example
See the instructions from the [v5.0 development page](https://github.com/DUNE-DAQ/oksconfgen/wiki/Setting-up-a-dunedaq-v5.0.0-Development-Area#running-the-listrev-example)

### Running with `drunc` instead of `nanorc`
See the separate [drunc Wiki page](https://github.com/DUNE-DAQ/drunc/wiki/Testing-the-OKS-configuration-(v5.0.0-and-later))
