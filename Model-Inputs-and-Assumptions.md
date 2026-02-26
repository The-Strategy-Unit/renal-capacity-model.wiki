**Model Inputs**

In the table below we outline all of the input models that drive the simulation, bar the incidence profile that comes from the SD component of Kidney-SCOPE. Listed with each model is the modelling family used to generate random values within the simulation (i.e. family of distribution or survival curve), the attribute/s we split the population by when fitting models, the data sources used to create the models and the level of granularity of the input model.

<img width="1012" height="513" alt="Table of inputs" src="https://github.com/user-attachments/assets/8b1a47ca-792e-4151-ac78-9ea1a0c6eb52" />

**Assumptions**

Routing and attribute models were constructed at the level of granularity of the model i.e. centre, region or national. Whereas the time to event distributions were modelled using the entire national data extract under the assumption that geography plays little to no part in the time spent in dialysis or living with transplant. This assumption was made with clinical input. This also improved the input model error, especially at centre level where, in some cases, there were only small cohorts of patients from which to fit the distributions. 

The UKRR data extract had limited information on the number of patients that require KRT but are diverted to conservative management before receiving any
treatment. There were also believed to be inconsistencies in the recording of when patients were removed from treatment for conservative management after having started KRT. In part this was because these patients passed away shortly after stopping treatment. For this reason we assumed that no patients in the model went to conservative management having received KRT. Instead patients go from any KRT modality directly to death. 

**Limitations**

* We note that the data extract from UKRR covered the period of the pandemic. This period had a large impact on kidney services, for this reason when
validating the model we only compared the output of the model and the real-system between 2010 and 2019. This data was however not removed when we performed model fitting as most of the time-to-event distributions operate over much longer (longer than the span of the pandemic) periods and to do so would have reduced the amount of data we had for fitting the models considerably. We do however acknowledge that there will have been some impact of this on those models. In future as we receive more data we expect the impact of this will gradually diminish. 

* At present the geographies covered by the tool relate to kidney centres and England’s regions which provide a healthcare provider view of the system. There is currently no way to view kidney care for an Integrated Care System (ICS) i.e. a commissioning body. Doing so could lead to higher impact from the model as ICSs plan and organise health and care services within local regions. Unfortunately ICS boundaries don’t align neatly with region or kidney centre boundaries and therefore further work is needed here to align patients to appropriate ICSs.