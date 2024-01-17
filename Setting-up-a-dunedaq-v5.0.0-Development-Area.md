## Setting up a dunedaq v5.0.0 Development Area
11-Jan-2024 - Work in progress (the following steps have been verified to work)
(Thanks to Kurt for making a wonderful "getting started" template)

:warning: :construction: At the moment, this system is in EARLY DEVELOPMENT, and you may experience issues! 🚧 :warning:

Reference links:
* general development: [software development workflow](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-release/development_workflow_gitflow/#phase-1-active-development-period), [DUNE DAQ Software Style Guide](https://dune-daq-sw.readthedocs.io/en/latest/packages/styleguide/)
* suggested Spack commands to learn about the characteristics of an existing software area are available [here](https://dune-daq-sw.readthedocs.io/en/v4.1.1/packages/daq-buildtools/#finding-info-on-your-work-area)
* an introduction to the "assets" system, which we use to store files that are not code, is [here](https://github.com/DUNE-DAQ/daq-assettools)
* testing: [NP04 computer inventory](https://twiki.cern.ch/twiki/bin/view/CENF/ComputerAssignments)
* other: [Working Group task lists](https://docs.google.com/spreadsheets/d/1q-aWGE42HWq0U6Cns2xQfGpxpBKQsgCIF8KxFdRsa5s), [List of DUNE-DAQ GitHub teams and repos](https://github.com/DUNE-DAQ/daq-release/blob/develop/docs/team_repos.md)
* Main [grafana dashboard](http://np04-srv-009:3000/d/46s_xKL4/daq-overview?orgId=1&refresh=5s)
* [Tag Collector](https://docs.google.com/spreadsheets/d/1yPNWi11mpVNB_TaaNvQZuzVSt3k9S34a1sUFM_WBHfk)
* [Latest test-tracking spreadsheet](https://docs.google.com/spreadsheets/d/1I-DKAgEsYF9AQ56rymz3Nulya0lRgWXYP3lBCA_z3SE)

1. create a new software area based on the latest nightly build (see step 1.iv for the exact `dbt-create` command to use)
   1. The steps for this are based on the [latest instructions for daq-buildtools](https://dune-daq-sw.readthedocs.io/en/latest/packages/daq-buildtools)
   1. As always, you should verify that your computer has access to _/cvmfs/dunedaq.opensciencegrid.org_
   1. If you are using one of the _np04daq_ computers, and need to clone packages, add the following lines to your .gitconfig file (once you do this, there will be no need to activate the web proxy each time you log in, and this means that you won't forget to disable it...):
      ```
      [http]
        proxy = http://np04-web-proxy.cern.ch:3128
        sslVerify = false
      ```

   1. Here are the steps for creating the new software area:
      ```
      cd <directory_above_where_you_want_the_new_software_area>
      source /cvmfs/dunedaq.opensciencegrid.org/setup_dunedaq.sh
      setup_dbt latest
      dbt-create -c -n NAFD24-01-11 <work_dir>  # NFD24-01-11 for SL7/CS8
      cd <work_dir>
      ```
   1. Please note that if you are following these instructions on a computer on which the DUNE-DAQ software has never been run before, there are several _system_ packages that may need to be installed on that computer.  These are mentioned in [this script](https://github.com/DUNE-DAQ/daq-docker/blob/develop/dockerfiles/c8-spack.dockerfile).  To check whether a particular one is already installed, you can use a command like `yum list libzstd` and check whether the package is listed under `Installed Packages`.
1. add the needed repositories to the /sourcecode area. 
   1. clone the repositories (the following block has some extra directory checking; it can all be copy/pasted into your shell window)
        ```
        # change directory to the "sourcecode" subdir, if possible and needed
        if [[ -d "sourcecode" ]]; then
            cd sourcecode
        fi
        # double-check that we're in the correct subdir
        current_subdir=`echo ${PWD} | xargs basename`
        if [[ "$current_subdir" != "sourcecode" ]]; then
            echo ""
            echo "*** Current working directory is not \"sourcecode\", skipping repo clones"
        else
            # finally, do the repo clone(s)
            git clone https://github.com/DUNE-DAQ/coredal.git -b develop
            # git clone https://github.com/DUNE-DAQ/appdal.git -b develop
            git clone https://github.com/DUNE-DAQ/appdal.git -b eflumerf/DFApplication
            git clone https://github.com/DUNE-DAQ/oksconfgen.git -b develop
            git clone https://github.com/DUNE-DAQ/oksdbinterfaces.git -b develop
            git clone https://github.com/DUNE-DAQ/listrev.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/appfwk.git -b feature/OKS            
            # git clone https://github.com/DUNE-DAQ/dfmodules.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/dfmodules.git -b eflumerf/DFApplication
            git clone https://github.com/DUNE-DAQ/readoutlibs.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/readoutmodules.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/fdreadoutlibs.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/fdreadoutmodules.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/flxlibs.git -b feature/OKS
            git clone https://github.com/DUNE-DAQ/dpdklibs.git -b feature/OKS
            cd ..
        fi

        ```
1. setup the work area, possibly install the latest _nanorc_ version, and build the software
   ```
   source env.sh
   dbt-build -j 20
   dbt-workarea-env

   ```

1. `dfmodules` contains unit tests which have been updated to use OKS, they can be run with 
   ```
   dbt-unittest-summary.sh
   ```

1. When you return to working with the software area after logging out, the steps that you'll need to redo are the following:
   * `cd <work_dir>`
   * `source ./env.sh`
   * `dbt-build`  # if needed
   * `dbt-workarea-env`  # if needed

### Running the `test-session` example configuration from `appdal`

1. We still need a configuration "boot.json" file to instantiate applications in NanoRC. Create a configuration directory (e.g. `test_config`) and create a boot.json:
   ```JSON
   {
    "apps": {
         "ru-1": {
            "exec": "daq_application_ssh",
            "host": "local",
            "port": 3333
         },
         "df-01": {
            "exec": "daq_application_ssh",
            "host": "local",
            "port": 3334
         },
         "dfo-01": {
            "exec": "daq_application_ssh",
            "host": "local",
            "port": 3335
        }
    },
    "env": {
        "DUNEDAQ_ERS_DEBUG_LEVEL": "getenv_ifset",
        "DUNEDAQ_ERS_ERROR": "erstrace,throttle,lstdout",
        "DUNEDAQ_ERS_FATAL": "erstrace,lstdout",
        "DUNEDAQ_ERS_INFO": "erstrace,throttle,lstdout",
        "DUNEDAQ_ERS_VERBOSITY_LEVEL": "getenv:1",
        "DUNEDAQ_ERS_WARNING": "erstrace,throttle,lstdout"
    },
    "exec": {
        "consvc_ssh": {
            "args": [
                "--bind=0.0.0.0:{APP_PORT}",
                "--workers=1",
                "--worker-class=gthread",
                "--threads=2",
                "--timeout=0",
                "--pid={APP_NAME}_{APP_PORT}.pid",
                "connection-service.connection-flask:app"
            ],
            "cmd": "gunicorn",
            "env": {
                "CONNECTION_FLASK_DEBUG": "getenv:2",
                "PATH": "getenv",
                "PYTHONPATH": "getenv"
            }
        },
        "daq_application_ssh": {
            "args": [
                "--name",
                "{APP_NAME}",
                "-c",
                "{CMD_FAC}",
                "-i",
                "{INFO_SVC}",
                "--configurationService",
                "oksconfig:test/config/test-session.data.xml"
            ],
            "cmd": "daq_application",
            "comment": "Application profile using PATH variables (lower start time)",
            "env": {
                "CET_PLUGIN_PATH": "getenv",
                "CMD_FAC": "rest://localhost:{APP_PORT}",
                "CONNECTION_SERVER": "localhost",
                "DETCHANNELMAPS_SHARE": "getenv",
                "DUNEDAQ_SHARE_PATH": "getenv",
                "INFO_SVC": "file://info_{APP_NAME}_{APP_PORT}.json",
                "LD_LIBRARY_PATH": "getenv",
                "PATH": "getenv",
                "TIMING_SHARE": "getenv",
                "TRACE_FILE": "getenv:/tmp/trace_buffer_{APP_HOST}_{DUNEDAQ_PARTITION}"
            }
        }
    },
    "external_connections": [],
    "hosts-ctrl": {
        "connectionservice": "localhost",
        "local": "localhost"
    },
    "hosts-data": {
        "local": "localhost"
    },
    "response_listener": {
        "port": 56789
    },
    "services": {
        "connectionservice": {
            "exec": "consvc_ssh",
            "host": "connectionservice",
            "port": 15000,
            "update-env": {
                "CONNECTION_PORT": "{APP_PORT}"
            }
        }
    }
   }
   ```

   A few notes on the sample file shown above:  
   * Since this is a pre-generated boot.json, it defaults to starting the Connectivity Service on port 15000.  
   * This configuration starts the ru-1, df-01, and dfo-01 apps defined in the OKS database
   * The OKS "database" file is in `sourcecode/appdal/test/config` and contains the rest of the configuration information.
   * You can test the SmartDaqApplication generation of modules and connections using `generate_modules_test test-session <app_name> sourcecode/appdal/test/config/test-session.data.xml`, where <app_name> is one of ru-1, df-01, or dfo-01

1. `nanorc --partition-number <num> <config name> test-session boot conf start_run <run number> wait 60 stop_run scrap terminate`
   * e.g. `nanorc --partition-number 2 test_config test-session boot conf start_run 111 wait 60 stop_run scrap terminate`
   * or, you can simply invoke `nanorc --partition-number 2 test_config test-session` by itself and input the commands individually
   * Note that the session name "test-session" refers to the OKS configuration database https://github.com/DUNE-DAQ/appdal/blob/eflumerf/DFApplication/test/config/test-session.data.xml

### The `test-session` Example Configuration (And setting up your own)

* The current example configuration is here: https://github.com/DUNE-DAQ/appdal/blob/eflumerf/DFApplication/test/config/test-session.data.xml
* It consists of several files
  1. `test-session.data.xml` is the main entry point for this configuration; it includes the other data files and defines the high-level objects like the Session, the DetectorConfig, and some of the Service entries.
  1. `fsm.data.xml` defines the state machine and the supported transition commands
  1. `hosts.data.xml` defines the hosts and processing resources
  1. `dummy-readoutmap.data.xml` defines the "front ends" present in the configuration
  1. `ru-segment.data.xml` defines the readout application (ru-1) and its module configurations
  1. `df-segment.data.xml` defines the dataflow applications (df-01 and dfo-01) and their module configurations _except_
  1. `data-store-params.data.xml` defines the output file configuration for df-01
* These files are placed in the `install/appdal/share/test/config` directory upon build (via the `daq_install()` CMake command, based on their location in `appdal/test/config`), where OKS can find them
* To create a new configuration, we are currently limited to copying files from an existing configuration, but tools are in development to generate the readout map from an existing one.
* XML files can be edited manually or by running `spack load dbe;dbe_main -f /path/to/file
  * Note the the DBE editor will read/modify included files from the install directory, so they may have to be copied back to the source directory

### Running the `listrev` example

1. We still need a configuration "boot.json" file to instantiate applications. Create a configuration directory (e.g. `listrev_test`) and create a boot.json:
   ```JSON
   {
    "apps": {
         "listrev": {
            "exec": "daq_application_ssh",
            "host": "listrev",
            "port": 3333
         },
         "listrev-g1": {
            "exec": "daq_application_ssh",
            "host": "listrev",
            "port": 3334
         },
         "listrev-g2": {
            "exec": "daq_application_ssh",
            "host": "listrev",
            "port": 3335
        }
    },
    "env": {
        "DUNEDAQ_ERS_DEBUG_LEVEL": "getenv_ifset",
        "DUNEDAQ_ERS_ERROR": "erstrace,throttle,lstdout",
        "DUNEDAQ_ERS_FATAL": "erstrace,lstdout",
        "DUNEDAQ_ERS_INFO": "erstrace,throttle,lstdout",
        "DUNEDAQ_ERS_VERBOSITY_LEVEL": "getenv:1",
        "DUNEDAQ_ERS_WARNING": "erstrace,throttle,lstdout"
    },
    "exec": {
        "consvc_ssh": {
            "args": [
                "--bind=0.0.0.0:{APP_PORT}",
                "--workers=1",
                "--worker-class=gthread",
                "--threads=2",
                "--timeout=0",
                "--pid={APP_NAME}_{APP_PORT}.pid",
                "connection-service.connection-flask:app"
            ],
            "cmd": "gunicorn",
            "env": {
                "CONNECTION_FLASK_DEBUG": "getenv:2",
                "PATH": "getenv",
                "PYTHONPATH": "getenv"
            }
        },
        "daq_application_ssh": {
            "args": [
                "--name",
                "{APP_NAME}",
                "-c",
                "{CMD_FAC}",
                "-i",
                "{INFO_SVC}",
                "--configurationService",
                "oksconfig:config/lrSession.data.xml"
            ],
            "cmd": "daq_application",
            "comment": "Application profile using PATH variables (lower start time)",
            "env": {
                "CET_PLUGIN_PATH": "getenv",
                "CMD_FAC": "rest://localhost:{APP_PORT}",
                "CONNECTION_SERVER": "localhost",
                "DETCHANNELMAPS_SHARE": "getenv",
                "DUNEDAQ_SHARE_PATH": "getenv",
                "INFO_SVC": "file://info_{APP_NAME}_{APP_PORT}.json",
                "LD_LIBRARY_PATH": "getenv",
                "PATH": "getenv",
                "TIMING_SHARE": "getenv",
                "TRACE_FILE": "getenv:/tmp/trace_buffer_{APP_HOST}_{DUNEDAQ_PARTITION}"
            }
        }
    },
    "external_connections": [],
    "hosts-ctrl": {
        "connectionservice": "localhost",
        "listrev": "localhost"
    },
    "hosts-data": {
        "listrev": "localhost"
    },
    "response_listener": {
        "port": 56789
    },
    "services": {
        "connectionservice": {
            "exec": "consvc_ssh",
            "host": "connectionservice",
            "port": 15000,
            "update-env": {
                "CONNECTION_PORT": "{APP_PORT}"
            }
        }
    }
   }
   ```

   A few notes on the sample file shown above:  
   * Since this is a pre-generated boot.json, it defaults to starting the Connectivity Service on port 15000.  
   * This configuration starts one app containing a generator, two reversers, and a validator, and two additional apps containing just generators
   * The OKS "database" file is in `sourcecode/listrev/config` and contains the rest of the configuration information.

1. `nanorc --partition-number <num> <config name> lr-session boot conf start_run <run number> wait 60 stop_run scrap terminate`
   * e.g. `nanorc --partition-number 2 listrev_test lr-session boot conf start_run 111 wait 60 stop_run scrap terminate`
   * or, you can simply invoke `nanorc --partition-number 2 listrev_test lr-session` by itself and input the commands individually
   * Note that the session name "lr-session" refers to the OKS configuration database https://github.com/DUNE-DAQ/listrev/blob/feature/OKS/config/lrSession.data.xml

#### Evaluating the `listrev` Run
   * `grep Exiting log_*` Will show the reported statistics. 
   * The example is targeted at 100 Hz, so the expected number of messages seen by ReversedListValidator should be at least 100 times the run duration. There should be three lists in each message (from the three generators), so it should report 300 times the run duration for the number of lists.
   * Messages are round-robined to the two reversers, so each should see 50*run_duration messages and 150*run_duration lists. They should have approximately equal values for the reported counters.
   * Generators should generate 100*run_duration lists and send all (or almost all) of them.


### Useful DBT and Spack commands for software areas

* `dbt-release-info`  # prints out the release type and name, and the base release name (version)
* `dbt-pkg-info <dunedaq_package_name>`  # prints out the package version and commit hash used by the release
* `dbt-src-status`  # prints out the branch names of source repos under sourcecode, and marks those with local changes with "*"
* `spack find --loaded -N <external_package_name>`, e.g. `spack find --loaded -N boost`  # prints out the version of the specified external package that is in use in the current software area
* `spack info fddaq`  # prints out the packages that are included in the `fddaq` bundle for the current software area
* `spack info dunedaq`  # prints out the packages that are included in the `dunedaq` (common) bundle for the current software area

Also see [here](https://dune-daq-sw.readthedocs.io/en/v4.1.1/packages/daq-buildtools/#finding-info-on-your-work-area).

### Monitoring the system

When running with _nanorc_, metrics reports appear in the `info_*.json` files that are produced (e.g. `info_dataflow_<portno>.json`).  We can collate these, grouped by metric name, using `python -m opmonlib.info_file_collator info_*.json` (default output file is `opmon_collated.json`).

It is also possible to monitor the system using a [graphic interface](https://github.com/DUNE-DAQ/kafkaopmon/wiki/Graphic-operational-monitoring).

### Notes on nanorc port offsets, including automatically-started ConnectivityService instances

From Pierre on 05-Apr-2023:
* for nano04rc: port_offset = 0 + partition_number * 500 https://github.com/DUNE-DAQ/nanorc/blob/develop/src/nanorc/__main_np04__.py#LL77C6-L77C45
* for nanorc: port_offset = 0 + partition_number * 500 https://github.com/DUNE-DAQ/nanorc/blob/develop/src/nanorc/cli.py#L108
* for nanotimingrc: port_offset = 300 + partition_number * 500 https://github.com/DUNE-DAQ/nanorc/blob/develop/src/nanorc/__main_timing__.py#L69

### Steps to enable and view TRACE debug messages 

Here are suggested steps for enabling and viewing debug messages in the TRACE memory buffer:
* set up your software area, if needed (e.g. `cd <work_dir>; source ./dbt-env.sh ; dbt-workarea-env`)
* `export TRACE_FILE=$DBT_AREA_ROOT/log/${USER}_dunedaq.trace`
   * this tells TRACE which file on disk to use for its memory buffer, and in this way, enables TRACE in your shell environment and in subsequent runs of the system with `nanorc`.
* run the application using the `nanorc` commands described above
   * this populates the list of already-enabled TRACE levels so that you can view them in the next step
* run `tlvls`
   * this command outputs a list of all the TRACE names that are currently known, and which levels are enabled for each name
   * TRACE names allow us to group related messages, and these names typically correspond to the name of the C++ source file
   * the bitmasks that are relevant for the TRACE memory buffer are the ones in the "maskM" column
* enable levels with `tonM -n <TRACE NAME> <level>`
   * for example, `tonM -n DataWriter DEBUG+5` (where "5" is the level that you see in the `TLOG_DEBUG` statement in the C++ code)
* re-run `tlvls` to confirm that the expected level is now set
* re-run the application
* view the TRACE messages using `tshow | tdelta -ct 1 | more`
   * note that the messages are displayed in reverse time order

A couple of additional notes:
* For debug statements in our code that look like `TLOG_DEBUG(5) << "test, test";`, we would enable the output of those messages using a shell command like `tonM -n <TRACE_NAME> DEBUG+5`.  A couple of notes on this...
   * when we look at the output of the bitmasks with the `tlvls` command, bit #5 is going to be offset by the number of bits that TRACE and ERS reserve for ERROR, WARNING, INFO, etc. messages.  At the moment, the offset appears to be 8, so the setting of bit "DEBUG+5" corresponds to setting bit #13.
   * when we view the messages with `tshow`, one of the columns in its output shows the level associated with the message (the column heading is abbreviated as "lvl").  Debug messages are prefaced with the letter "D", and they include the number that was specified in the C++ code.  So, for our example of level 5, we would see "D05" in the `tshow` output for the "test, test" messages.
* There are many other TRACE 'commands' that allow you to enable and disable messages.  For example,
   * `tonMg <level>` enables the specified level for *all* TRACE names (the "g" means global in this context)
   * `toffM -n <TRACE NAME> <level>` disables the specified level for the specified TRACE name
   * `toffMg <level>` disables the specified level for *all* TRACE names
   * `tlvlM -n <TRACE name> <mask>` explicitly sets (and un-sets) the levels specified in the bitmask
