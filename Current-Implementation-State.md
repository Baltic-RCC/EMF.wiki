**Last updated 2023-08-16**

## Overall remarks
* No blocking issues identified (but no final validation of full CGM is yet done)
* Speed and performance seems suitable for EMF process
* Some CIM data missing in python version of powsybl (Area information)

## Proof of Concept Status
1. OPDM Integration - Done
1. Validation - Done
2. Scaling - Done
3. Merge - Done
3. Merge export - Done
4. Model Replacement - TODO
5. QAS Reporting - TODO

## Known issues
1. powsybl does not support binary data loading - Solved
2. powsybl does not support binary data export, needs additional post processing - TODO
3. For Areas EIC not available - TODO
4. Merged export not available (1xSV and Nx(EQ, SSH, TP)), needs additional post processing - TODO
5. Mapping of all EMF LF settings to LF settings not 1:1
6. Form LF results no island identification and island size, needs additional post processing
7. Not all IGM-s could solved, needs investigation (both model and LF settings) - TODO 
8. powsybl SV instance export contains ShuntCompensatorSections for EquivalentShunt - In progress (https://github.com/powsybl/powsybl-core/issues/2672)
9. powsybl SV some Tap Steps are not exported - TODO
10. powsybl SV has issues with KirchoffsFristLaw - TODO
