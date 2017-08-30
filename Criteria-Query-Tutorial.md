Criteria Query has 6 parts
The 6 parts mimic the fundamental blocks of SQL construct (Select, where clause, order, group, limit).
1. <a href="#part1" title="part1" target="#part1">Select</a>
2. <a href="#part2" title="part2" target="#part2">Query -> Criteria </a>
3. <a href="#part3" title="part3" target="#part3">Query -> Values </a>
4. <a href="#part4" title="part4" target="#part4">Order</a>
5. <a href="#part5" title="part5" target="#part5">Group</a>
6. <a href="#part6" title="part6" target="#part6">Limit</a>

## <a name="part1">Select</a>
<br>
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
## <a name="part2">Query->Criteria</a>
<br>
This is where you can add criteria for filtering. There is one mandatory condition for any criteria query request. The user has to always provide the experiment id. So, the most basic form of criteria query will be

```javascript
	"query": {"criteria": "experiment_id=?"}
```
We can choose values by referring <a href="#cols" title="cols" target="#cols">Data Format</a> and combine with relational operators =,>,<,<>,<=….We can also choose boolean operators.<br>
Eg: 

```javascript
"query": {"criteria":"(paco_version=? and experiment_version<>?) or (paco_version=? and experiment_version=?)"}
```
The actual values we need to filter will be replaced by '?' in Query->Criteria<br>
Optional: No. Minimum of experiment_id is required.<br>

## <a name="part3">Query->Values</a>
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

## <a name="part4">Order</a>
<br>
This is where we specify the order in which we need to retrieve the records. It could be ascending or descending. This can be a list of columns. Refer <a href="#cols" title="cols" target="#cols">Data Format</a>
Eg:

* <code> "order":"who" </code>-> Orders by the participant email for each event in ascending
* <code> "order":"who desc" </code>-> Orders by the participant email for each event in descending
* <code> "order":"who desc, response_time asc" </code>-> Orders by the participant  email in descending, and within each email, it will order by response time ascending


Optional: Yes. If no ordering is specified, Ordering might vary each time for the same request. <br>

## <a name="part5">Group</a>
<br>This is where we specify the data to group on, if we want to do some aggregate functions( sum, avg, count(*)…etc of some columns based on grouping of other columns.
<br>
Optional: Yes. 
<br>
## <a name="part6">Limit</a>
<br>
This is where we specify the number of records we need at a time. If we have a huge record set, we can also batch requests in this format. <br>

* <code> "limit" : "100" </code> -> limit to the first 100 records<br>
* <code> "limit" : "100, 0"</code> -> limit to the first 100 records (0 based counting, record 0 to record 99 will be returned) <br>
* <code> "limit" : "100, 100" </code> -> limit to 100 records but starting from position 100  ( record 100 to record 199 will be returned) <br>
* <code> "limit" : "100, 200" </code> -> limit to 100 records but starting from position 200 ( record 200 to record 299 will be returned)<br>
Each output will correspond to a record. If there are 4 questions answered in an event, there will be four records returned.<br>

Optional: Yes. If no limit is specified, It will load all records. If it is a huge experiment, we might end up in a request taking longer.
<br>
## <a name="cols">Data Format</a>
<table>
<th>Description</th><th>key word</th><th>Data Type</th>
<tr><td>The unique id we store for each of the events </td><td>id</td><td>number</td></tr>
<tr><td>The unique id to differentiate each of the different experiments run with PACO  </td><td>experiment_id</td><td>number</td></tr>
<tr><td>participant email (anonymized) </td><td>who</td><td>string</td></tr>
<tr><td>The date and time when the event reaches the paco application  </td><td>when</td><td>string</td></tr>
<tr><td>Mode in which we receive the data </td><td>app_id</td><td>string</td></tr>
<tr><td>Version of the paco app  </td><td>paco_version</td><td>string</td></tr>
<tr><td>Name of the experiment </td><td>experiment_name</td><td>string</td></tr>
<tr><td>Name of the experiment group </td><td>group_name</td><td>string</td></tr>
<tr><td>The date and time when the client responded </td><td>response_time</td><td>string</td></tr>
<tr><td>The version of the experiment that has been used to generate an event </td><td>experiment_version</td><td>string</td></tr>
<tr><td>The timezone of the client (This can vary depending upon the default values set at various levels) </td><td>client_timezone</td><td>string</td></tr>
<tr><td>joined status of a participant in the experiment </td><td>joined</td><td>number</td></tr>
<tr><td>Variable name in the experiment</td><td>text</td><td>string</td></tr>
<tr><td>The answer from participant</td><td>answer</td><td>string</td></tr>

</table>

<br>

## <a name="examples">Examples</a>
### Custom Responses
<br>1. Get first thousand participant emails
<br><code>
{"select":["who"], "query": {"criteria": "experiment_id=?  ","values":[6013856]}, "group":"who","limit":"1000,0"}
 </code>

<br>2. Get latest response time
<br><code>
{"select":["response_time"], "query": {"criteria": "experiment_id=?  ","values":[6013856]},"order": "response_time desc","limit":"1"}
</code>

<br>3. Get earliest response time 
<br><code>
{"select":["response_time"], "query": {"criteria": "experiment_id=?  ","values":[6013856]},"order": "response_time asc","limit":"1"}
</code>

<br>4. Get joined status and time for all participants
<code>
{"select":["who","response_time"], "query": {"criteria": "experiment_id=? and joined=?  ","values":[6013856,1]},"order": "response_time desc"}
</code>

<br>5. Get all responses for 1 question for all participants
<br><code>
{"select":["who","answer"], "query": {"criteria": "experiment_id=? and text=?  ","values":[6013856,"inputname"]},"order": "response_time asc","limit":"1000"}
</code>

<br>6. Get all distinct responses for 1 question along with the number of times that response occurred
<br><code>
{"select":["answer", count(*)], "query": {"criteria": "experiment_id=? and text=?  ","values":[6013856,"inputname"]},"group":"answer","limit":"1000"}
</code>

<br>7. Get all distinct questions
<br><code>
{"select":["text"], "query": {"criteria": "experiment_id=?","values":[6013856]},"group":"text","limit":"1000"}
</code>
<br>(or)
<br><code>
{"select":["distinct text"], "query": {"criteria": "experiment_id=?","values":[6013856]},"limit":"1000"}
</code>

<br>8. Get all probable answers for all question for all users
<br><code>
{"select":["text", "answer"], "query": {"criteria": "experiment_id=?","values":[6013856]},"group":"text,answer","limit":"1000"}
</code>

<br>9. Get number of responses where the answer is on or after a particular date and time
<br><code>
{"select":["count(*)","answer"], "query": {"criteria": "experiment_id=? and text=? and answer=? and response_time>?","values":[6013856,"inputname","tt","2017/03/29 06:42:44"]},"group":"text","limit":"1000"}
</code>

<br>10. Get number of total events so far
<br><code>
{"select":["count(*)"], "query": {"criteria": "experiment_id=?","values":[6013856]},"limit":"1000"}
</code>

<br>11. Get total number of outputs so far
<br><code>
{"select":["count(*)"], "query": {"criteria": "experiment_id=?","values":[6013856]},"order":"answer","limit":"1000"}
</code>

<br>12. Get the users who have responded today
<br><code>
{"select":["who, count(*)"], "query": {"criteria": "experiment_id=? and response_time>?","values":[6013856,"2017/08/24 06:42:44"]},"group":"who","limit":"1000"}
</code>
