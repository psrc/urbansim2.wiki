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

## Developer model

The developer model consists of two parts:
1. Feasibility model
2. Developer picker (runs separately for residential and non-residential projects)

See [UDST example](https://github.com/UDST/developer/blob/master/docs/examples.rst).

The following text describes how it works. It is currently developed in the branch newdeveloper.

### Feasibility model

It is implemented in the orca step [`proforma_feasibility`](https://github.com/psrc/urbansim2/blob/newdeveloper/psrc_urbansim/models.py#L120).

1. Using the zoning dataset, various parcel attributes are computed (`max_far`, `max_dua`, `max_height`), as well as other parcel attributes are derived from buildings.
2. The parcel dataset is reduced to empty parcels and those that can be redeveloped.
3. Create a feasibility dataset, i.e. set of projects that can be developed on parcels (function [`run_feasibility`](https://github.com/psrc/urbansim2/blob/newdeveloper/psrc_urbansim/developer_models.py#L173); it is adopted from [here](https://github.com/urbansim/urbansim_parcels/blob/master/urbansim_parcels/utils.py#L744)).

_More details to come._




