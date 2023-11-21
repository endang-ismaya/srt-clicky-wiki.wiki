## 2023/11/21 @v230
> MO Profile
- Add New Feature 'MO Profile'
  - Create 'Get Site Tech'
  - Create 'NR Profile'

## 2023/11/15 @v226
> SRT
- Update: LteCross

## 2023/11/14 @v225
> SRT
- Update: NRGS, CBIF, LteENDC, LteCross

## 2023/11/12 @v224
> SRT
- Update: NRGS

## 2023/11/11 @v223
> SRT
- Update: LteMaster, CBIF

## 2023/11/05 @v222
> SRT
- Update: Event, LteMaster, CBIF

## 2023/11/05 @v221
> SRT
- Update: NRGS, CBIF

## 2023/11/02 @v220
> SRT
- update NRGS: NRCellCU, NRCellDU, SystemConstant

## 2023/11/02 @v219
> SRT
- Fix error ReportConfigEUtraInterFreqLb

## 2023/11/01 @v218
> SRT
- Update LteMaster
- Update LteENDC

## 2023/10/06 @v217
> SRT
- Update TODO CBIF

## 2023/09/29 @v216
> SRT
- Update TODO LteMaster
- Update TODO CBIF

## 2023/09/27 @v215
> SRT
- Update TODO LteMaster

## 2023/09/11 @v212
> SRT
- Add PRV Selection
- Add CSD Selection
- Add ER Selection
- Add CMA Selection
- Remove Steps: FixedZoneN78, pico, Netco, MOCN, AggresiveOutback
- Add Steps: CBIF, Event

## 2023/07/01 @v205
> SRT
- Update GS for NRGS--> Line 44-60
- Update GS for LteCross--> Line 51-65

## 2023/06/28 @v203
> SRT
- Update GS for LteMaster
- Update GS for LteCross--> EUtranFreqRelation::connectedModeMobilityPrio

## 2023/06/26 @v201
> SRT
- Update GS for LteMaster Line 214-235, NRGS Line 19 - 24

## 2023/06/22 @v200
> GoTix
- Update json and suffix for UeMCEUtranFreqRelProfile

## 2023/06/21 @v199
> SRT
- Update GS for NRGS (Line 2-12, 18, 43)

## 2023/06/20 @v198
> SRT
- Update GS for LteENDC

## 2023/06/18 @v197
> SRT
- Update GS for LteMaster

## 2023/06/15 - 2023/06/16 @v1.9.4/1.9.5
> SRT
- Update GS for LteMaster

## 2023/05/23 @v1.8.8 / v1.9.0
> SRT
- Update GS for NRGS

## 2023/05/04 @v1.8.5
> SRT
- Update GS for LteSmall

## 2023/05/03 @v1.8.4
> SRT
- Update GS
- Add Market Combobox 

## 2023/04/15 @v1.8.1
> SRT
- EUtranFreqRelation::qQualMinRsrqCe default to 0

## 2023/04/13 @v1.8.0
> SRT
- Update GS Baseline

## 2023/04/12 @v1.7.9
> SRT
- Update GS Baseline
- Update LteMaster-->EUtranFreqRelation::eutranFreqToQciProfileRelation

## 2023/04/11 @v1.7.8
> SRT
- Update GS Baseline
- Add LteMaster-->EUtranFreqRelation::eutranFreqToQciProfileRelation

## 2023/04/10 @v1.7.7
> SRT
- Update GS Baseline
- Fix Error regarding B66 Freqband on ReportConfigSearch

## 2023/04/10 @v1.7.6
> SRT
- Update GS Baseline
- Update GTA and GVA Cluster Suffixes

## 2023/04/04 @v1.7.4
> SRT
- Update GS Baseline
- Add RachRootSequence Calculation

## 2023/03/23 @v1.7.3
> SRT
- Update GS Baseline

## 2023/03/22 @v1.7.2
- Update Tool Security Profile

## 2023/03/21 @v1.7.1
> GotIX
- Update NR_ueMCNrFreqRelProfile

## 2023/03/20 @v1.7.0
> SRT
- Update GS Baseline

## 2023/03/14 @v1.6.9
> SRT
- Update GS Baseline

## 2023/03/08 @v1.6.8
> SRT
- Update GS Baseline

## 2023/02/28 @v1.6.3
> SRT
- Update GS Baseline
- Fix LteCross::VoicePrio Error

## 2023/02/22 @v1.6.2
> SRT
- Update GS Baseline
> Main
- Fix error when Version Check is failed from the server

## 2023/02/15 @v1.6.1
> SRT
- Update GS Baseline
- Update CIQ_FINAL_TEMPLATE_REVD

## 2023/02/09 @v1.6.0
> SRT
- Update GS Baseline

## 2023/02/02 @v1.5.9
> RELATION
- Fix the Bug on GetFCN

## 2023/02/02 @v1.5.8
> RELATION
- Remove the requirements of the "SRT Template"
- Update FCN Sources
1. L_UtranFreqRelation => take from ciq sheet UtranFreqRelation => DONE => OK
2. L_EUtranFreqRelation -> take from ciq sheet EUtranFreqRelation => DONE => OK
3. L_GUtranFreqRelation -> take from ciq sheet NR CIQ => DONE => OK
4. NR_EUtranFreqRelation -> take from ciq sheet EUtranFreqRelation => DONE => OK
5. NR_NRFreqRelation -> take from ciq sheet NR CIQ => DONE => OK
6. NR_NREUtrancellRelation -> take from ciq sheet GUtranCellRelation => DONE => OK
7. L_EUtrancellRelation => take from ciq sheet eUtran NeighRelations => DONE => OK
8. L_GUtranCellRelation -> take from ciq sheet GUtranCellRelation => DONE => OK
9. L_NRCellRelation -> take from ciq sheet NR_Intra_Relations/NR_Inter_Relations => DONE => OK

## 2023/01/31 @v1.5.6
> SRT
- Update GS Baseline

## 2023/01/30 @v1.5.4
> SRT
- Remove the "Add SystemContants" and "CIQ to Log" Button
- Add ESS information from CIQ to CellInfo

<img src="https://user-images.githubusercontent.com/42441496/215354470-e2e1dedb-38f8-45bc-911e-acf0409ed97c.png" alt="GS Step" width="200"/>  

- Update GS Baseline

## 2023/01/26 @v1.5.3
> SRT
- GS Baseline Update

## 2023/01/25 @v1.5.2
> SRT
- GS Baseline Update

> ClickParser:
- JSON Profile Location: C:\irs\srt-clicky\click_parser\profiles

![image](https://user-images.githubusercontent.com/42441496/214626435-ed5d15ea-b971-4321-af49-f229b16ded61.png)

- JSON Profile New Combo Selection
<img src="https://user-images.githubusercontent.com/42441496/214626794-02b65309-73b9-496c-89d0-148e0e77e580.png" alt="GS Step" width="800"/>  

## 2023/01/24 @v1.5.1
> SRT
- Update CellFace from Alpha, Beta, etc.. to posCellBearing/Bearing value
<img src="https://user-images.githubusercontent.com/42441496/214245323-e10c9146-e508-4958-9a83-5a3fd215e9a7.png" alt="GS Step" width="600"/>  

> ClickParser
- New ClickParser Tab (MORAN/KGUTS Replacement)
<img src="https://user-images.githubusercontent.com/42441496/214245415-1a5e2219-8536-49b3-bcf4-314adcd66558.png" alt="GS Step" width="800"/>  

- Embedded SystemConstants  
![image](https://user-images.githubusercontent.com/42441496/214249478-278b0b75-7300-4c73-b702-ed6ec9fb9ddf.png)


## 2023/01/18 @v1.4.6
> CIQ Audit
- Add NR Intra Relation
- Add NR Inter Relation

![image](https://user-images.githubusercontent.com/42441496/213153131-fcfe954e-66a1-4895-aea0-345c32dd6c5a.png)

## 2023/01/17 @v1.4.5
> SRT
- Update GS IRS TODO

## 2023/01/16 @v1.4.4
> CIQ Audit
- Update essScLocalId and essScPairId reference to sheet NR CIQ 

## 2023/01/16 @v1.4.2
> SRT
- Add New Step "GPS" (default is on)  
<img src="https://user-images.githubusercontent.com/42441496/212605607-cdc18600-4d7e-4f87-8ca2-61a4405ee7da.png" alt="GS Step" width="600"/>  

- Add New CIQ Input 
<img src="https://user-images.githubusercontent.com/42441496/212605744-66ff96ff-320a-4f2c-8b23-bd75e9a1cc78.png" alt="GS Step" width="600"/>

- GS IRS-TODO Update 797-805, 877-882, 885-908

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