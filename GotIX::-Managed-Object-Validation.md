> Creating Managed Object
with JSON file as a reference  
updated: 2022/12/19


## JSON File
The JSON file is located on: _C:\irs\srt-clicky\mo_validation_  
![image](https://user-images.githubusercontent.com/42441496/208361898-5559c139-f2a0-43f2-a330-646b08b2939f.png)


The keys required are:
- "pre_script": use to print a pre-script like starting a log, etc
- "post_script": use to close a log or other hard-coded script
- "script_number": use to identify the number of the script (.mos)
- "create_mo": use to put the key value of MO and the Crn/ other Script

```JSON
{
    "pre_script": [
        "l mkdir $SITENAME_Execution",
        "$timeCheck = `date \"+%y%m%d_%H%M%S\"`",
        "l+ $SITENAME_Execution/$SITENAME_Exe_MoDefinition_$timeCheck.log",
        "",
        "gs+",
        "alt",
        "",
        ""
    ],
    "post_script": ["", "l-", "", "gs-", "alt"],
    "script_number": "00",
    "create_mo": {
        "ENodeBFunction=1,SubscriberGroupProfile=FWA": [
            "crn ENodeBFunction=1,SubscriberGroupProfile=FWA",
            "end",
            "else",
            "fi",
            ""
        ]
    }
}
```

## Required Fields
The Required Fields:
- Loc Code
- RND/CIQ File
- Region

## How To
1. The required fields are fulfilled, then click "Get Data" (step 4)
2. The tool will provide Site Ids (based on the RND file) and the JSON Reference (based on the JSON file above)
![image](https://user-images.githubusercontent.com/42441496/208363270-b81252d1-171f-4350-9d88-2fd991bbcd0c.png)
3. Select "Site Id" and the "JSON Reference" (steps 5 & 6)
4. Click "Create MO Script" (step 7)
![image](https://user-images.githubusercontent.com/42441496/208363533-9ebbf3fa-69c9-4c3a-bf86-ed7d7c07465f.png)
5. Message box completed will be shown and the "OK" Button will open the folder that consists of the scripts
![image](https://user-images.githubusercontent.com/42441496/208363757-9f0a8439-960e-4d64-813b-c36927cb1548.png)


