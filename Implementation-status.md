This page describes the current status of the implementation on the [dev branch](https://github.com/psrc/urbansim2/tree/dev).

## Real estate price model
### Residential

* Estimation works
* Needs a re-estimation
* Config files: ``repmres.yaml`` (input to estimation), ``repmrescoef.yaml`` (output of estimation and input to simulation)

### Non-Residential

* Estimation works
* Needs a re-estimation
* Config files: ``repmnr.yaml`` (input to estimation), ``repmnrcoef.yaml`` (output of estimation and input to simulation)

## Household location choice model

* Currently, uses random sampling of alternatives with equal weights.
* Would like to base the weights on current location (i.e. sample more alternatives from close by than from further away). Scott Bridwell wrote code for it - need to incorporate it.
* Estimation (mechanically) works
* Needs a re-estimation; one coefficient for the in-migrants sub-model results in value 3 (which is bad).
* In the current estimation dataset we have 2063 residents and 568 in-migrants (is it correct?)
* When we estimate, the estimation households are added to all households to create the households universe.
* For simulation, currently there are no capacity restrictions (Scott's code should help).

