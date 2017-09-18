# Automated Measurement of Systems for Energy and Temperature Reporting (AMESTER)

AMESTER is a software tool to remotely collect power, temperature, fan speed, and performance data from IBM servers and control power management policies in those servers. 

It has interfaces for BladeCenter, 
                      POWER, and 
                      x86 rack-mount systems. 

AMESTER provides functions to 1) download and graph sensors, 
                              2) read and write any named variables in EnergyScale firmware, 
                              3) Collect 1 ms resolution traces on any sensor or named variable, 
                              4) collect 32 ms resolutions traces on SCOM addresses and correlate them with 
                                    sensors and named variables, and 
                              5) control remote jobs to be run on servers. 

The user can control AMESTER by writing scripts in the popular TCL language to automate the operation modes of the server and collection of data. AMESTER can attach to multiple servers simultaneously to enable cluster-level power management studies.


## Future Work
1) put up more examples of running tcl under amester.
2) Get working on OpenBMC.
3) Get working on PPC64 like Ubuntu.
