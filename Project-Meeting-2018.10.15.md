## Attendees:
* Mark, Hana, Stefan, Peter, Brice, Mike
## Purpose
* First project meeting with full team to discuss resumption of UrbanSim 2 development
* Discuss development priorities- Developer Model, Allocation, Sampling
## Developer Model:
* Issues with existing UrbanSim 2 developer model:
  * Multiple proposals- for a given project, multiple proposals should be available during the selection process, not just the one with the highest ROI. 
  * Competition between types- Proposals during selection process should not be limited to either residential or non-residential when zoning supports both uses. Mixed use should also be supported.
  * More detail in Hana's Denver presentation. Will add link.
* Some of these Issues have been addressed in UDST's Developer repository: https://github.com/UDST/developer     
## Allocation Mode:
* PSRC's Urbansim implementation allows for control totals to be applied at sub-regional geographies. 
* PSRC's Landuse forecasts are created using allocation mode to meet jurisdictional growth targets. 
* This is a must have for UrbanSim 2. 
* Current implementation runs allocation mode every five years to ensure control totals are met. Allocation mode basically runs, in a loop, an Urbansim instance for each jurisdictional control total. 
* Give us an opportunity to think of a better implementation, perhaps run for every simulation year. 
## Sampling:
* Need to support targeted sampling:
  * For example- in the hlcm, use household income group to sample alternatives that meet a min and max price range for each income group.
  * Explore possible ways to implement this, including how Urbansim currently does it.  
 








