Criteria Query has 6 parts
The 6 parts mimic the fundamental blocks of SQL construct (Select, where clause, order, group, limit).
1. <a href="#part1" title="part1" target="#part1">Select</a>
2. <a href="#part2" title="part2" target="#part2">Query -> Criteria </a>
3. <a href="#part3" title="part3" target="#part3">Query -> Values </a>
4. <a href="#part4" title="part4" target="#part4">Order</a>
5. <a href="#part5" title="part5" target="#part5">Group</a>
6. <a href="#part6" title="part6" target="#part6">Limit</a>

<a name="part1">Select</a>
    How to determine what we need to put in Select.<br>
    Criteria Query API supports two kinds of response formats.
    The two formats are described below<br>
	a. All data captured for each event. <br>
	This format will give almost all the data Paco has captured as part of each event.
	Eg:
```javascript
	{
    		"id": 612992,
		"experimentId": 47154748,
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
	
b. Custom response where one can pick and choose which data you want. <br>
This format will give only specific data that is requested in the comma separated list. Refer <a href="#cols" title="cols" target="#cols"> Data Format</a> <br>
	 	
Eg: To view only the experiment name and experiment version for all users 
```javascript
	{
 	   "experiment_name": "GetByQuery Test",
    	   "experiment_version": 16,
    	   "who": "xxx@yyy.zzz"
	}
```
Select query value will be dependent on the response format chosen. Eg: <br>
Option a -> {"select":["*"]} <br>
Option b -> {"select":["who", "experiment_name","experiment_version"]}
<br>
Optional: Yes. Default format will be Option a.
<br>
<a name="part2">Query->Criteria</a>
<br>
How to determine what we need to put in Query->Criteria: <br>
This is where you can add criteria for filtering. There is one mandatory condition for any criteria query request. The user has to always provide the experiment id. So, the most basic form of criteria query will be
```javascript
	"query": {"criteria": "experiment_id=?"}
```
We can choose values by referring <a href="#cols" title="cols" target="#cols">Data Format</a> and combine with relational operators =,>,<,<>,<=….We can also choose boolean operators.<br>
Eg: 
```javascript"query": {"criteria":"(paco_version=? and experiment_version<>?) or (paco_version=? and experiment_version=?)"}```
The actual values we need to filter will be replaced by '?' in Query->Criteria<br>
Optional: No. Minimum of experiment_id is required.
<a name="part3">Query->Values</a>
<br>
How to determine what we need to put in Query->Values :
<br>
This is where you can add the real values for each of the conditions specified in Query -> Criteria
There has to be a value for each of the ? in Query->Criteria, in this part Query->Values. <br>
Eg:
```javascript
	"query": {"criteria": "experiment_id=? and text=? and response_date>?","values":[47156048,"color","2017/03/29 06:42:44"]}
```
The value should be in double quotes if it is a string <br>
The value should be without any quotes if it is any form of number <br>
Date should be in the format yyyy/mm/dd hh:mm:ss  <br>
Refer <a href="#cols" title="cols" target="#cols">Data Format</a> <br> to check if it is a number or string
<br>
Optional: No. Minimum of experiment_id value is required
<a name="part4">Order</a>
<br>
How to determine what we need to put in order
<br>
This is where we specify the order in which we need to retrieve the records. It could be ascending or descending. This can be a list of columns. Refer <a href="#cols" title="cols" target="#cols">Data Format</a>
Eg:
<code>
"order":"who" -> Orders by the participant email for each event in ascending
"order":"who desc" -> Orders by the participant email for each event in descending
"order":"who desc, response_time asc" -> Orders by the participant  email in descending, and within each email, it 
will order by response time ascending
</code>

Optional: Yes. If no ordering is specified, Ordering might vary each time for the same request. <br>

<a name="part5">Group</a>
<br>
How to determine what we need to put in group :
<br>This is where we specify the data to group on, if we want to do some aggregate functions( sum, avg, count(*)…etc of some columns based on grouping of other columns.
<br>
Optional: Yes. 
<br>
<a name="part6">Limit</a>
<br>
How to determine what we need to put in limit :
<br>
This is where we specify the number of records we need at a time. If we have a huge record set, we can also batch requests in this format. <br>
<code>
"limit" : "100" -> limit to the first 100 records<br>
"limit" : "100, 0" -> limit to the first 100 records (0 based counting, record 0 to record 99 will be returned) <br>
"limit" : "100, 100" -> limit to 100 records but starting from position 100  ( record 100 to record 199 will be returned) <br>
"limit" : "100, 200" -> limit to 100 records but starting from position 200 ( record 200 to record 299 will be returned)<br>
Each output will correspond to a record. If there are 4 questions answered in an event, there will be four records returned.<br>
</code>
Optional: Yes. If no limit is specified, It will load all records. If it is a huge experiment, we might end up in a request taking longer.
