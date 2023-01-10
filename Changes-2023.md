## 2023/01/10 @v1.4.0
> GotIX
- Add Create MO Script Suffix (Make sure to select the correct profile for suffixes)
<img src="https://user-images.githubusercontent.com/42441496/211575873-452a65b0-1a09-4b51-b625-96fece096ddc.png" alt="MO Suffix" width="600"/>

## 2023/01/09 @v1.3.9
> SRT
- Add New Step __LteSmall__ (default is off)
![image](https://user-images.githubusercontent.com/42441496/211315397-31e6a366-0cf9-4d59-869f-178beb8dc257.png)
- Add New ComboBox Selection
  - Site Build => InBuilding, Outdoor
  - Site Type => Macro, Small Cell, Pico Cell, DAS, Dot Cell
  - FWA Option => Non_FWA, FWA_Option1, FWA_Option2, FWA_Option3, FWA_Option4 (Has no connection to any suffix yet)
![image](https://user-images.githubusercontent.com/42441496/211316035-e7f2c925-ba50-4eec-b659-7a217a749a62.png)



## 2023/01/03 @v1.3.8
> CIQ Audit
- Set data_only=True (ignore formula) for collecting data from CIQ  
- Fix GUtranCellRelation Column OSS from Anr Naming to 'UNDEFINED' while it is not defined  
<img src="https://user-images.githubusercontent.com/42441496/210286262-32b3878f-966c-4d7f-94a6-f42f2669da89.png" alt="GUtranCellRelation" width="860"/>


> SRT
- Add ExternalENodeBFunction::eranPrioritizationDisabled to LteMaster  
<img src="https://user-images.githubusercontent.com/42441496/210286408-a9e0e411-16c6-470d-94a1-f60449c2e6f4.png" alt="GUtranCellRelation " width="860"/>


## 2023/01/02 @v1.3.7
> SRT
- Fix the Error on "Get Info"
- Set data_only in collect_ciq_ix.py

## 2023/01/01 @v1.3.6
> CIQ Audit
- Add GUtranCellRelation
- Add NR_Coverage
- Add NR_Polygon
> SRT
- Update GS IRS-TODO line 712 - 796
> Main
- Add update version notification