## Processing the NBM data
The Python script https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/NBM_Data/processNBMdata.py was used to pre-process the raw NBM data .csv files. Specifically, the following quantities are calculated for each building in the raw NBM data .csv file:

- Total CO2 emissions (kg/year)
- Total energy all uses (kWh/year)
- Total wall insulation area (m^2)
- Installed heat pumps power in Megawatts

And the unneeded rows for each building are removed, such that each building has a single row in the processed NBM data .csv file.

A key point to note is that we assume the electricity usage = 60% of total energy usage and gas usage = 40% of total energy usage, as calculated in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/NBM_Data/processNBMdata.py#L32-L34
```
filteredNBMdf["Total energy all uses (kWh/year)"] = filteredNBMdf["238 Annual delivered total energy all uses"] + filteredNBMdf["338 Annual delivered total energy all uses"]
filteredNBMdf["Electricity use (60% of total kWh/year)"] = filteredNBMdf["Total energy all uses (kWh/year)"]*0.6
filteredNBMdf["Gas use (40% of total kWh/year)"] = filteredNBMdf["Total energy all uses (kWh/year)"]*0.4
```
. This simple 60%/40% split for electricity & gas usages is agreed after discussion with colleagues from Energy Systems Catapult.

## Conversion from policy configuration to installation speed of technologies
The following conversion was performed:

Policy configuration “High”, “Medium”, or “Low” for [‘Thermal comfort', ‘Mass electrification', ‘Energy resilience’] ⟹ percentages of buildings in NBM data get new technologies (Heat pumps, Solar PV, External wall Insulation, EV charge points) installed each year, where these buildings are randomly chosen. 

The policies “High”, “Medium”, “Low” for [‘Thermal comfort', ‘Mass electrification', ‘Energy resilience’] are converted to some "intensities" representing installation speed of technologies, according to a relation table ![image](https://user-images.githubusercontent.com/24193630/161809415-412d6fcd-f183-45fd-80f0-75dd7b7df44a.png) provided by colleagues from Cityscape Digital and implemented in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L53-L56
```
    # New approach: using the relation table to convert 3x3 policy configs to relative intensities of the 3 techs, as in
    # https://github.com/moriartyjm/DTVisualisation/issues/27#issuecomment-1095726680
    # order of techs: [Heat pumps, Solar PV, External wall Insulation, EV charge points]
    policy_tech_relation = np.array([[0.8,0.5,0],[0,0.3,0],[0.2,0,0.9],[0,0.2,0.1]]) # the 4x3 table in the GitHub comment above, with the above order or techs
```
.

After this conversion, the maximum and minimum intensities are calculated in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L57-L58
```
    min_intensities = np.sum(policy_tech_relation, axis=1)
    max_intensities = np.sum(policy_tech_relation*3, axis=1)
```
and mapped to earliest and latest year of finishing the technologies' installation https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L59-L60
```
    earliest_finishing_year = np.ones(len(policy_tech_relation))*2035
    latest_finishing_year = np.ones(len(policy_tech_relation))*2065
```
, by a linear map as in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L65-L77
```
    tech_intensities = policy_tech_relation*1.0
    for i in np.arange(len(policy_configs)):
        if policy_configs[i].upper() == 'M':
            tech_intensities[:,i] = tech_intensities[:,i]*2.0
        elif policy_configs[i].upper() == 'H':
            tech_intensities[:,i] = tech_intensities[:,i]*3.0
    tech_intensities = np.sum(tech_intensities, axis = 1)
    action = np.zeros(len(tech_intensities))
    for i in np.arange(len(action)):
        action[i] = 1.0/(latest_finishing_year[i] 
                         + (tech_intensities[i]-min_intensities[i])*(earliest_finishing_year[i]-latest_finishing_year[i])
                         /(max_intensities[i]-min_intensities[i])
                         - 2022)
```
, where the `action` contains % of NBM buildings per year to get technologies installed.

## Simulating the year-by-year installation of the 4 technologies
The converted `action` is applied to `env` by https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L128
```
        observation, reward, done, _ = env.step(action)
```
each year from 2022 to 2070 (`env.param.steps_per_episode = 49`), and the `env.state` contains several data structures to store the current status of 4 technologies' installation https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/reference_environment/env.py#L136-L142
```
        # initial deployments tables of the 4 techs, initialized as # of buildings-by-4 array of all False
        self.deployedTF = np.full((len(param.serialanon), param.techs), False)
        # initial status of the NBM data table of current year, initialized as rawNBMdf_FFF which is the year=2022 rows of TTT_combined_report.csv
        # self.currentNBMtable = param.rawNBMdf_FFF
        # initialized as year = 1000:
        self.currentNBMtable = param.filteredNBMdf.query("year == 1000")
        self.currentNBMtable1RowPerBldg = param.filteredNBMdf_singleRow.query("year == 1000")
```
, which are changed in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/reference_environment/env.py#L251-L266
```
    action_NumOfBldg = np.zeros(len(action), dtype=int)
    for i in np.arange(param.techs): # for each of the 4 techs [Heat pumps, Solar PV, External wall Insulation, EV charge points]
        # impose a maximum number of building to be deployed by the total number of buildings without the new technology:
        action_NumOfBldg[i] = int(np.clip(action[i]*len(state.deployedTF), 0, np.sum(~state.deployedTF[:,i])))
        # random sampling of buildings to be deployed with new tech:
        state.deployedTF[np.random.choice(np.nonzero(~state.deployedTF[:,i])[0], action_NumOfBldg[i], replace=False),i] = True
    # convert 2d Boolean array to 1d array of binary values with a preceding 1 (i.e., +1000), using list comprehension:
    # year = np.array([int(''.join(i)) for i in (deployedTF[:,:-1]*1).astype(str)]) + 1000
    # convert 2d Boolean array to 1d array of binary values with a preceding 1 (i.e., +1000), using vectorized operations:
    year = state.deployedTF[:,:-1]*1 # convert Boolean TF to bit 1 or 0, for the 3 techs relevant to the NBM data
    # year = year.dot(1 << np.arange(year.shape[-1])) + 2022 # convert to the 'year' convention in the NBM data csv
    # year = year.dot(1 << np.arange(year.shape[-1] - 1, -1, -1)) + 2022
    year = year.dot(1 << np.arange(year.shape[-1] - 1, -1, -1)) # vectorized conversion to decimal using the .dot() product
    year = np.vectorize(np.binary_repr)(year).astype(int) + 1000 # vectorized conversion back to binary and then +1000 to add a preceding 1
    state.currentNBMtable = param.filteredNBMdf.loc[list(zip(param.serialanon,year))]
    state.currentNBMtable1RowPerBldg = param.filteredNBMdf_singleRow.loc[list(zip(param.serialanon,year))]
```
.

## Mapping the buildings in NBM data to 3 visualization levels
The following mappings were performed: 

1672 buildings in NBM data ⟹ 3 visualization levels: 374 local authority districts in UK, 280 divisions in Manchester, 39 3D virtual building in local street view's viewport.

The mappings are defined in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L87-L96
```
    weights_UKareaID = np.zeros((len(env.param.serialanon), 374))
    NumBldg_perUKareaID = int(len(env.param.serialanon)*0.02)
    for i in np.arange(weights_UKareaID.shape[-1]):
        weights_UKareaID[np.random.choice(np.arange(len(weights_UKareaID)), NumBldg_perUKareaID, replace=False),i] = 1.0/NumBldg_perUKareaID
    weights_ManAreaID = np.zeros((len(env.param.serialanon), 282))
    NumBldg_perManAreaID = int(len(env.param.serialanon)*0.02)
    for i in np.arange(weights_ManAreaID.shape[-1]):
        weights_ManAreaID[np.random.choice(np.arange(len(weights_ManAreaID)), NumBldg_perManAreaID, replace=False),i] = 1.0/NumBldg_perManAreaID
    Local39BldgSelectionTF = np.full(len(env.param.serialanon), False)
    Local39BldgSelectionTF[np.random.choice(np.arange(len(Local39BldgSelectionTF)), 39, replace=False)] = True
```
, where for UK and Manchester views, the weights are equal to 0 if a NBM building doesn't belong to a local authority district/Manchester division, or equal to `1/(# of buildings chosen to belong to this local authority district/Manchester division)`, such that this weight can be used to calculate averages of metrics, which will be used to represent this local authority district/Manchester division. And for local view, the Boolean indicator is used to identify which NBM building is to be shown in the local street view's viewport.

## Calculating the relevant metrics and averages year-by-year
The calculation is done in the loop of https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L126
```
    while not done:
```
, and the key assumption is https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L122-L123
```
    maxNumBldgUK = 25000000.0 # According to https://www.statista.com/statistics/232302/number-of-dwellings-in-england/ there are approx. 25 million homes in the UK, as discussed in https://github.com/moriartyjm/DTVisualisation/issues/27#issuecomment-1115952033
    aveEVchargingPointPowerMW = 0.0072 # 7.2 kW = 0.0072 Mega Wats, as discussed in https://github.com/moriartyjm/DTVisualisation/issues/27#issuecomment-1120257736
```
, which assumes that the total number of buildings in UK is 25,000,000 and the averaged power of all electric vehicle charging points is 7.2kW or 0.0072 Mega Wats (these assumptions are made after discussions between the RangL team and colleagues from Cityscape Digital). The ratio of total number of buildings in UK to 1672 (# of NBM buildings) is used to map metrics calculated from NBM data to estimated total metrics of the entire UK as in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L165-L172
```
        techSummary[0,env.state.step_count] = int(np.sum(env.state.deployedTF[:,1])*maxNumBldgUK/env.state.deployedTF.shape[0])
        techSummary[1,env.state.step_count] = np.sum(env.state.currentNBMtable1RowPerBldg["renewables/pv_peakpower_front"]/1000)*maxNumBldgUK/env.state.deployedTF.shape[0]
        techSummary[2,env.state.step_count] = int(np.sum(env.state.deployedTF[:,0])*maxNumBldgUK/env.state.deployedTF.shape[0])
        techSummary[3,env.state.step_count] = np.sum(env.state.currentNBMtable1RowPerBldg["Installed heat pumps power in Megawatts"])*maxNumBldgUK/env.state.deployedTF.shape[0]
        techSummary[4,env.state.step_count] = int(np.sum(env.state.deployedTF[:,3])*maxNumBldgUK/env.state.deployedTF.shape[0])
        techSummary[5,env.state.step_count] = np.sum(env.state.deployedTF[:,3])*aveEVchargingPointPowerMW*maxNumBldgUK/env.state.deployedTF.shape[0]
        techSummary[6,env.state.step_count] = int(np.sum(env.state.deployedTF[:,2])*maxNumBldgUK/env.state.deployedTF.shape[0])
        techSummary[7,env.state.step_count] = np.sum(env.state.currentNBMtable1RowPerBldg["Total wall insulation area (m^2)"])/1e+6*maxNumBldgUK/env.state.deployedTF.shape[0]

```
, and the averaged power of EV charging points 0.0072 MW is used to estimate the total installed rated EV charging power in Megawatts (as required by colleagues from Cityscape Digital) in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L170
```
        techSummary[5,env.state.step_count] = np.sum(env.state.deployedTF[:,3])*aveEVchargingPointPowerMW*maxNumBldgUK/env.state.deployedTF.shape[0]
```
.

## Output the calculations to plain .csv files
The visualization requires specific format/data structure (as in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/Visualization_Data/Data.Docs.pdf), and the calculated metrics and values are converted and exported to the required format as in https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L174-L211
```
    avePctPump_UKareaID = np.array(avePctPump_UKareaID).T
    avePctSolar_UKareaID = np.array(avePctSolar_UKareaID).T
    avePctInsulation_UKareaID = np.array(avePctInsulation_UKareaID).T
    avePctEV_UKareaID = np.array(avePctEV_UKareaID).T
    aveEER_UKareaID = np.array(aveEER_UKareaID)
    aveElecUse_UKareaID = np.array(aveElecUse_UKareaID)
    aveGasUse_UKareaID = np.array(aveGasUse_UKareaID)
    aveEmissions_UKareaID = np.array(aveEmissions_UKareaID)
    aveEER_UKareaID_BestVal = np.amax(aveEER_UKareaID, axis=0)
    aveElecUse_UKareaID_BestVal = np.amin(aveElecUse_UKareaID, axis=0)
    aveGasUse_UKareaID_BestVal = np.amin(aveGasUse_UKareaID, axis=0)
    aveEmissions_UKareaID_BestVal = np.amin(aveEmissions_UKareaID, axis=0)
    aveEER_UKareaID = ((aveEER_UKareaID - np.amin(aveEER_UKareaID, axis=0))/np.ptp(aveEER_UKareaID, axis=0)).T
    aveElecUse_UKareaID = ((aveElecUse_UKareaID - np.amin(aveElecUse_UKareaID, axis=0))/np.ptp(aveElecUse_UKareaID, axis=0)).T
    aveGasUse_UKareaID = ((aveGasUse_UKareaID - np.amin(aveGasUse_UKareaID, axis=0))/np.ptp(aveGasUse_UKareaID, axis=0)).T
    aveEmissions_UKareaID = ((aveEmissions_UKareaID - np.amin(aveEmissions_UKareaID, axis=0))/np.ptp(aveEmissions_UKareaID, axis=0)).T
    
    avePctPump_ManAreaID = np.array(avePctPump_ManAreaID).T
    avePctSolar_ManAreaID = np.array(avePctSolar_ManAreaID).T
    avePctInsulation_ManAreaID = np.array(avePctInsulation_ManAreaID).T
    avePctEV_ManAreaID = np.array(avePctEV_ManAreaID).T
    aveEER_ManAreaID = np.array(aveEER_ManAreaID)
    aveElecUse_ManAreaID = np.array(aveElecUse_ManAreaID)
    aveGasUse_ManAreaID = np.array(aveGasUse_ManAreaID)
    aveEmissions_ManAreaID = np.array(aveEmissions_ManAreaID)
    aveEER_ManAreaID_BestVal = np.amax(aveEER_ManAreaID, axis=0)
    aveElecUse_ManAreaID_BestVal = np.amin(aveElecUse_ManAreaID, axis=0)
    aveGasUse_ManAreaID_BestVal = np.amin(aveGasUse_ManAreaID, axis=0)
    aveEmissions_ManAreaID_BestVal = np.amin(aveEmissions_ManAreaID, axis=0)
    aveEER_ManAreaID = ((aveEER_ManAreaID - np.amin(aveEER_ManAreaID, axis=0))/np.ptp(aveEER_ManAreaID, axis=0)).T
    aveElecUse_ManAreaID = ((aveElecUse_ManAreaID - np.amin(aveElecUse_ManAreaID, axis=0))/np.ptp(aveElecUse_ManAreaID, axis=0)).T
    aveGasUse_ManAreaID = ((aveGasUse_ManAreaID - np.amin(aveGasUse_ManAreaID, axis=0))/np.ptp(aveGasUse_ManAreaID, axis=0)).T
    aveEmissions_ManAreaID = ((aveEmissions_ManAreaID - np.amin(aveEmissions_ManAreaID, axis=0))/np.ptp(aveEmissions_ManAreaID, axis=0)).T
    
    local39BldgEER = np.array(local39BldgEER).T
    local39BldgElecUse = np.array(local39BldgElecUse).T
    local39BldgGasUse = np.array(local39BldgGasUse).T
    local39BldgEmissions = np.array(local39BldgEmissions).T
```
, https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L233-L296
```
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(avePctPump_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/HP/UK-HP-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(avePctSolar_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/Solar/UK-Solar-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(avePctInsulation_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/Insulation/UK-Insulation-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(avePctEV_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/EV/UK-EV-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(aveEER_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/EER/UK-EER-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(aveElecUse_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/Elec/UK-Elec-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(aveGasUse_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/Gas/UK-Gas-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
                pd.DataFrame(aveEmissions_UKareaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/Emission/UK-Emission-' + ''.join(policy_configs) + '.csv', index=False)
    
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(avePctPump_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/HeatPumps/Manchester-HP-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(avePctSolar_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/Solar/Manchester-Solar-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(avePctInsulation_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/Insulation/Manchester-Insulation-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(avePctEV_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/EV/Manchester-EV-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(aveEER_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/EER/Manchester-EER-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(aveElecUse_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/Elec/Manchester-Elec-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(aveGasUse_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/Gas/Manchester-Gas-' + ''.join(policy_configs) + '.csv', index=False)
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
                pd.DataFrame(aveEmissions_ManAreaID, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/Emission/Manchester-Emission-' + ''.join(policy_configs) + '.csv', index=False)
    
    pd.concat([pd.Series(np.array(['Solar1','Solar2','HP1','HP2','EV1','EV2','Insulation1','Insulation2']), name = 'TechID'), 
                pd.DataFrame(techSummary, columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Technology/Technology-' + ''.join(policy_configs) + '.csv', index=False)
    
    
    pd.concat([pd.Series(np.tile(np.arange(39)+1, 4), name = 'BuildingID'), 
                pd.DataFrame(np.vstack((local39BldgEER, local39BldgElecUse, local39BldgGasUse, local39BldgEmissions)), 
                             columns = np.arange(2022,target_year+1))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/LocalView/Metrics/LocalView-' + ''.join(policy_configs) + '.csv', index=False)
    
    pd.concat([pd.Series(np.arange(39)+1, name = 'BuildingID'), 
                pd.DataFrame(local39BldgFinishingYears, 
                             columns = np.array(['HP', 'Solar', 'Insulation', 'EV']))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/LocalView/Technology/LocalView-' + ''.join(policy_configs) + '.csv', index=False)
```
, https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L311-L317
```
    pd.concat([pd.Series(np.arange(374)+1, name = 'AreaID'), 
               pd.DataFrame(np.vstack((aveEER_UKareaID_BestVal, 
                                       aveElecUse_UKareaID_BestVal, 
                                       aveGasUse_UKareaID_BestVal, 
                                       aveEmissions_UKareaID_BestVal)).T, 
                            columns = np.array(['Max EER', 'Min Elec', 'Min Gas', 'Min Emissions']))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/UK/UK-BestValue.csv', index=False)
```
, and https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/middleware_func.py#L332-L347
```
    pd.concat([pd.Series(np.arange(282)+1, name = 'AreaID'), 
               pd.DataFrame(np.vstack((aveEER_ManAreaID_BestVal, 
                                       aveElecUse_ManAreaID_BestVal, 
                                       aveGasUse_ManAreaID_BestVal, 
                                       aveEmissions_ManAreaID_BestVal)).T, 
                            columns = np.array(['Max EER', 'Min Elec', 'Min Gas', 'Min Emissions']))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/Manchester/Manchester-BestValue.csv', index=False)
    
    
    pd.concat([pd.Series(np.arange(39)+1, name = 'BuildingID'), 
               pd.DataFrame(np.vstack((local39BldgEER_BestVal, 
                                       local39BldgElecUse_BestVal, 
                                       local39BldgGasUse_BestVal, 
                                       local39BldgEmissions_BestVal)).T, 
                            columns = np.array(['Max EER', 'Min Elec', 'Min Gas', 'Min Emissions']))], axis=1).to_csv(
                    '../Visualization_Data/MiddlewareGeneratedOutputs/LocalView/Metrics/LocalView-BestValue.csv', index=False)
```
.

## Batch-run all 27 policy configurations
There are 3x3 = 27 all possible policy configurations, and https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/run_middleware_policyInputByUser.py takes one policy config as input (specified by a user) and then exports the plain .csv files, and https://github.com/rangl-labs/DTVisualisation-clone/blob/054ee8700cbc69bbb6bb748377f1a2683bfbc078/rangl/batch_run_middleware_allPolicyConfigs.py will batch-generate plain .csv files for all 27 policy configs.