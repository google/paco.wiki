Criteria Query has 6 parts
1. Select <a href="#part1" title="part1" target="#part1">part1</a>
2. Query -> Criteria
3. Query -> Values
4. order
5. group
6. limit 

<a name="part1">Part 1</a> How to determine what we need to put in Select
	Identify which data format you want
	a. All data captured for each event 
	This format will give almost all the data Paco has captured as part of each event.
	Eg:
	{
    		"id": 6121114269908992,
		"experimentId": 4715479116546048,
    		"who": "xxxx@yyy.zzz",
    		"when": 1477612800000,
    		"appId": "Android",
    		"pacoVersion": "4.2.23",
    		"experimentName": "GetByQuery Test",
		"experimentGroupName": "New Group",
    		"responseTime": 1477587600000,
    		"experimentVersion": 13,
    		"timezone": "-07:00",
    		"actionTriggerId": 0,
    		"actionTriggerSpecId": 0,
    		"actionId": 0,
    		"joined": true,
    		"sortDate": "2016-10-28",
    		"missedSignal": false,
    		"emptyResponse": false,
    		"responses": [
        		{
            			"name": "color",
            			"answer": "red"
        		},
        		{
            			"name": "Form Duration",
            			"answer": "11"
        		}
    		]
	}
	
	b. Pick and choose which data you want to see
	This format will give only specific data that is requested in the list
	Hint: How to add values to the request list
	This will be comma separated value list
	 	
	Eg: To view only the experiment name and experiment version for all users 
	{
 	   "experiment_name": "GetByQuery Test",
    	   "experiment_version": 16,
    	   "who": "xxx@yyy.zzz"
	}

If you choose Option a -> {"select":["*"]}
	      Option b -> {"select":["who", "experiment_name","experiment_version"]}

