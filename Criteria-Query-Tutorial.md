Criteria Query has 6 parts
1. Select <a href="#part1" title="part1" target="#part1">How to</a>
2. #### Query -> Criteria <a href="#part2" title="part2" target="#part2">How to</a>
3. #### Query -> Values <a href="#part3" title="part3" target="#part3">How to</a>
4. #### order <a href="#part4" title="part4" target="#part4">How to</a>
5. #### group <a href="#part5" title="part5" target="#part5">How to</a>
6. #### limit <a href="#part6" title="part6" target="#part6">How to</a>

<a name="part1">Part 1</a>
    How to determine what we need to put in Select.<br>
    Identify which data format you want. The options are described below<br>
	a. All data captured for each event. <br>
	This format will give almost all the data Paco has captured as part of each event.
	Eg:
```javascript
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
```
	
b. Pick and choose which data you want to see. <br>
This format will give only specific data that is requested in the comma separated list. <a href="#cols" title="cols" target="#cols">How to</a> <br>
	 	
Eg: To view only the experiment name and experiment version for all users 
```javascript
	{
 	   "experiment_name": "GetByQuery Test",
    	   "experiment_version": 16,
    	   "who": "xxx@yyy.zzz"
	}
```
If you choose<br>
Option a -> {"select":["*"]} <br>
Option b -> {"select":["who", "experiment_name","experiment_version"]}
<br>
<a name="part2"> Part2 - How to determine what we need to put in Query->Criteria</a>
<br>
This is where you can add criteria for filtering. There is one mandatory condition for any criteria query request. The user has to always provide the experiment id. So, the most basic form of criteria query will be
```javascript
	"query": {"criteria": "experiment_id=?"}
```
We can choose the column names <a href="#cols" title="cols" target="#cols">Here</a> and then use the relational operators =,>,<,<>,<=….We can also choose boolean operators.<br>
Eg: 
```javascript"query": {"criteria":"(paco_version=? and experiment_version<>?) or (paco_version=? and experiment_version=?)"}```
The actual values we need to filter will be replaced by ? in Query->Criteria

<a name="part3">Part 3 - How to determine what we need to put in Query->Values</a>
<br>
This is where you can add the real values for each of the conditions specified in Query -> Crietria
There has to be a value for each of the ? in part 2, in this part 3. <br>
Eg:
```javascript
	"query": {"criteria": "experiment_id=? and text=? and response_date>?","values":[4715479116546048,"color","2017/03/29 06:42:44"]}
```
The value should be in double quotes if it is a string. <br>
The value should be without any quotes if it is any form of number. <br>
Date should be in the format yyyy/mm/dd hh:mm:ss . <br>
Refer <a href="#cols" title="cols" target="#cols">Here</a> <br> to check if it is a number or string
<br>
<a name="part4">Part 4 - How to determine what we need to put in order</a>
<br>
This is to determine if we need to retrieve the records in some specific order. It could be ascending or descending. This can be a list of columns specified <a href="#cols" title="cols" target="#cols">Here</a>
Eg:
<code>
"order":"who" -> Orders by the participant email for each event in ascending
"order":"who desc" -> Orders by the participant email for each event in descending
"order":"who desc, response_time asc" -> Orders by the participant  email in descending, and within each email, it 
will order by response time ascending
</code>

Optional: Yes, But, Ordering might vary each time. <br>

<a name="part5">Part 5 - How to determine what we need to put in group</a>
<br>This is to determine if we want to do some aggregate functions( sum, avg, count(*)…etc of some columns based on grouping of other columns.
<br>
Optional: Yes. 
<br>
<a name="part6">Part 6 - How to determine what we need to put in limit</a>
This is to determine how many records we need at a time. If we have a huge record set, we can also batch requests in this format. <br>
<code>
"limit" : "100" -> limit to the first 100 records<br>
"limit" : "100, 0" -> limit to the first 100 records (0 based counting, record 0 to record 99 will be returned) <br>
"limit" : "100, 100" -> limit to 100 records but starting from position 100  ( record 100 to record 199 will be returned) <br>
"limit" : "100, 200" -> limit to 100 records but starting from position 200 ( record 200 to record 299 will be returned)<br>
Each output will correspond to a record. If there are 4 questions answered in an event, there will be four records returned.<br>
</code>
Optional: Yes. It will load all records. If it is a huge experiment, we might end up in a request taking longer.
