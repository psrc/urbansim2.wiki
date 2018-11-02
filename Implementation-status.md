This page describes the current status of the implementation on the [dev branch](https://github.com/psrc/urbansim2/tree/dev).

# Table of contents
- [Real estate price model](#id-repm)
- [Household location choice model](#id-hlcm)
- [Developer model](#id-proforma)
  - [Inputs](#inputs)
  - [Feasibility model](#feasibility-model)
  - [Developer picker](#developer-picker)

<a id="id-repm"></a>
# Real estate price model

## Residential

* Estimation works
* Needs a re-estimation
* Config files: ``repmres.yaml`` (input to estimation), ``repmrescoef.yaml`` (output of estimation and input to simulation)

## Non-Residential

* Estimation works
* Needs a re-estimation
* Config files: ``repmnr.yaml`` (input to estimation), ``repmnrcoef.yaml`` (output of estimation and input to simulation)

<a id="id-hlcm"></a>
# Household location choice model

* Currently, uses random sampling of alternatives with equal weights.
* Would like to base the weights on current location (i.e. sample more alternatives from close by than from further away). Scott Bridwell wrote code for it - need to incorporate it.
* Estimation (mechanically) works
* Needs a re-estimation; one coefficient for the in-migrants sub-model results in value 3 (which is bad).
* In the current estimation dataset we have 2063 residents and 568 in-migrants (is it correct?)
* When we estimate, the estimation households are added to all households to create the households universe.
* For simulation, currently there are no capacity restrictions (Scott's code should help).

<a id="id-proforma"></a>
# Developer model

The developer model consists of two parts:
1. Feasibility model
2. Developer picker (runs separately for residential and non-residential projects)

See [UDST example](https://github.com/UDST/developer/blob/master/docs/examples.rst).

The following text describes how it works. It is currently developed in the branch [newdeveloper](https://github.com/psrc/urbansim2/tree/newdeveloper). 
<!-- As of 10/16/2018, the repo UDST/developer should be set to use the keep-suboptimal branch.-->

## Inputs

1. parcels table
2. buildings table
3. target vacancies table
3. development templates table and development template components table
4. development constraints table
5. table zoning_heights with columns plan_type_id, max_far, max_dua, max_height
6. Table parcel_zoning is automatically created by combining development_constraints and zoning_heights. It is indexed by three attributes: parcel_id, generic_land_use_type_id, constraint_type
7. Feasibility model uses the configuration file [proforma.yaml](https://github.com/psrc/urbansim2/blob/newdeveloper/configs/proforma.yaml)
8. Developer picker uses configuration files [res_developer.yaml](https://github.com/psrc/urbansim2/blob/newdeveloper/configs/res_developer.yaml) (for residential projects) and [nonres_developer.yaml](https://github.com/psrc/urbansim2/blob/newdeveloper/configs/nonres_developer.yaml) (for non-residential projects).

## Feasibility model

It is implemented in the orca step [`proforma_feasibility`](https://github.com/psrc/urbansim2/blob/fd48bf15e5fcc985abc86d52d7e4fb66f339d89e/psrc_urbansim/models.py#L272) and in the [run_feasibility](https://github.com/psrc/urbansim2/blob/fd48bf15e5fcc985abc86d52d7e4fb66f339d89e/psrc_urbansim/developer_models.py#L175) function.

1. Using the parcel_zoning dataset, parcel attributes `max_far`, `max_dua`, `max_height` are derived. Using the buildings table, attributes `ave_unit_size` and `land_cost` are computed. 
2. The parcel dataset is reduced to empty parcels and those that can be redeveloped. This dataset will be further called "sites". The redevelopment filter is set in the model, currently the variable [capacity_opportunity_non_gov](https://github.com/psrc/urbansim2/blob/newdeveloper/psrc_urbansim/vars/variables_parcels.py#L51) which does include empty parcels.
3. Create a feasibility dataset, i.e. set of projects that can be developed on parcels (function [`run_feasibility`](https://github.com/psrc/urbansim2/blob/fd48bf15e5fcc985abc86d52d7e4fb66f339d89e/psrc_urbansim/developer_models.py#L175); it is adopted from [here](https://github.com/urbansim/urbansim_parcels/blob/master/urbansim_parcels/utils.py#L744)):
    1. Object of class `SqFtProForma` is created. It holds default settings about forms.
    2. This object is updated, so that the default values are replaced with values coming from templates and template components. It results in 34 forms (from 8 building types).
    3. Price for each use (or building type) is computed on each site. The corresponding function is passed via the `parcel_price_callback` argument. Currently it is simply the land value implemented in [parcel_price_placeholder](https://github.com/psrc/urbansim2/blob/a6358863b907ac5a88828172440ba2b36fd44108/psrc_urbansim/developer_models.py#L33). But the idea is that each building type can have different price. These price arrays are appended to the dataset of sites as new columns with the same names as building types. TODO: _Get the price right._
    4. For each form it is determined on which parcel it is allowed. The corresponding function is passed via the argument `parcel_use_allowed_callback`. Currently it is [parcel_is_allowed_func](https://github.com/psrc/urbansim2/blob/0e95d049351e0521befe0b463c12010798d9218f/psrc_urbansim/developer_models.py#L47). It compares the building type distribution in the form with the allowed zoning.
    5. For each form and parking configuration (surface, deck, underground), profitability is generated. This step is the core function of the model. It is implemented in [_lookup_parking_cfg](https://github.com/UDST/developer/blob/60949cda202c3e033b74e9e3bc95aff85104d44a/developer/sqftproforma.py#L655). It weights the price column by the building type distribution to arrive at "weighted_rent". Various callback functions can be passed here, including such that modify the dataset of sites, revenues, costs and profits. Also, the maximum profit for each form (column `max_profit`) is calculated.
    6. If more than one proposal per parcel is to be kept, the data frame is sorted by the `max_profit` column in a decreasing order, and the largest `proposals_to_keep` proposals are kept. Otherwise, only the maximum profit proposal is kept. 
    7. Residential cost can be converted to yearly rent by applying a cap rate.
    8. After iterating over all forms, results are concatenated, stored in orca as a table `feasibility` and returned. Multiple proposals per parcel are stored as separate records in a long format. Thus, the dataset index (which is parcel_id) does not need to be unique. TODO: _Filter out proposals within a certain percentage of the maximum profit on parcels, e.g. 65%._


## Developer Picker

Runs separately for residential and non-residential. It is implemented in the [run_developer](https://github.com/psrc/urbansim2/blob/fd48bf15e5fcc985abc86d52d7e4fb66f339d89e/psrc_urbansim/developer_models.py#L275) function.

1. Using the target vacancies table and the existing number of agents in each building type, compute the required number of units (job spaces or residential units) to build.
2. Infeasible proposals are removed. Here, column `ave_unit_size` is set to be minimum of the `min_unit_size` settings (set to 400). Only proposals on parcels smaller then `max_parcel_size` are kept (currently set to 2,000,000 which still eliminates a few proposals). Residential units are computed as `residential_sqft / ave_unit_size`. Job spaces are computed as `non_residential_sqft / bldg_sqft_per_job` where `bldg_sqft_per_job` is configured to be 400. TODO: _Set bldg_sqft_per_job to be an array as in opus-urbansim._
3. Net units for each proposal are calculated and only those proposals are kept where net units is positive.
4. Selection probabilities are computed. One can pass an own function for this computation (argument `profit_to_prob_func`). By default it is `max_profit` per sqft scaled to sum to 1 over all proposals.
5. Proposals are selected, by default using the probabilities above. If multiple proposals per parcel are selected, only the first one per parcel is kept and more proposals are sampled until there are either no proposals left or the target vacancy is met. User can supply her/his own selection function via the argument `custom_selection_func`. 
6. The building type of new buildings is added using the callback function `form_to_btype_callback`. This is currently `None`, thus no building types are set. Note that there is one building per parcel, which makes it difficult to set building types for mix-use buildings. The sanfran project for example chooses a building type randomly from a set of types per form ([see here](https://github.com/UDST/sanfran_urbansim/blob/7b9857d886c296653aa5dac1579a4e3bfd98ee80/models.py#L90)).
7. New buildings are added to the old buildings.

TODO: _A big issue with this model is that it builds only one building per parcel. Thus, one cannot distinguish between different types of units on mix-use parcels, e.g. when multiple components are all non-residential or all residential. Can we modify the model to allow multiple buildings per parcel?_ 

TODO: _The target units is suppose to be an integer, i.e. one number for all residential proposals and one number for all non-residential proposals. In our case it is a dictionary with one number per building type. The function [_select_buildings](https://github.com/UDST/developer/blob/60949cda202c3e033b74e9e3bc95aff85104d44a/developer/develop.py#L406) assumes it is an integer and prints out warning that there are not enough units to build. Need to write `custom_selection_func` to do the selection by building type._





