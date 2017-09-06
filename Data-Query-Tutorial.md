Data Query tool is a simple JSON based filtering tool to help retrieve data that has been collected using PACO for an experiment. The various features that the tool supports are 
* Filter - Retrieve only some records that match the filter conditions. 
* Order - Order in which the response should be returned. 
* Limit - Maximum number of records returned in each request. In case the data set is considerable large, this feature also supports pagination. 
* Group - To group data based on certain variables, and retrieve aggregate numbers for that group. 
<br>Eg: Get the _number of people_ who answered for a variable/question 'Name'. Here _number of people_ is the aggregate number and the grouping of data is based on whether the participant has answered the question 'Name' or not. 
* Projection - Two kinds of projections are supported. Paco Event JSON format and the Explicit Projection JSON format. Examples of these projection types can be found  <a href="#projectionFormats" title="projectionFormats" target="#projectionFormats">here </a>.
<br>
Each of the above mentioned features are bundled and made configurable using a single JSON request. Roughly each feature is configured using each of the JSON request component. Let us look at the requestJSON and the responseJSON.

## Request JSON:
This is composed of the following 6 components. Except for the Query->Criteria and Query->Values all the other components are optional. When a value for the particular request component is not specified, the data query tool sets default values. 
<br>
1. <a href="#part1" title="part1" target="#part1">Query -> Criteria </a><br>
2. <a href="#part2" title="part2" target="#part2">Query -> Values </a><br>
3. <a href="#part3" title="part3" target="#part3">Order</a><br>
4. <a href="#part4" title="part4" target="#part4">Group</a><br>
5. <a href="#part5" title="part5" target="#part5">Limit</a><br>
6. <a href="#part6" title="part6" target="#part6">Select</a>

### <a name="requestSkeleton">Request Skeleton</a>
```javascript
{
"query": 
    {
     "criteria": "",
     "values":[]
    },
"order":"",
"group":"",
"limit":"",
"select":[] 
}
```


## Response JSON:
The response JSON can be of two kinds. Paco Event JSON format and Explicit Projection JSON Format. The Data Query tool determines the kind of response format depending on the value for the <a href="#part6" title="part6" target="#part6">Select</a> component of the request JSON. If the value of 'Select' component is '*', then the Data Query tool sends all the events in the PacoEvent JSON Format. If the value of 'Select' component is anything else other than '*', then the Data Query tool sends all the events in the Explicit Projection JSON Format.

### <a name="projectionFormats">Response Formats</a>
* Paco Event JSON Format: This format gives most of the information that has been captured for each event.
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

* Explicit Projection JSON Format: This format helps the researcher decide the format in which they would want the response.
Eg: To view only the experiment name and experiment version for all users 
```javascript
	{
 	   "experiment_name": "GetByQuery Test",
    	   "experiment_version": 16,
    	   "who": "xxx@yyy.zzz"
	}
```

<br>The intent and purpose of this Data Query tool is in very close resemblance to the select query in SQL. Hence the request format of this tool is loosely based on the select SQL Query clauses. We can see how each of the features of this tool map to the request component in the request JSON which is then mapped to the SQL select query clauses <a href="#mappingDQRequestAndSQLQuerySelect" title="mappingDQRequestAndSQLQuerySelect" target="#mappingDQRequestAndSQLQuerySelect">here </a>..
<br>


## <a name="part1">Query->Criteria</a>
Let us try to filter the data with respect to one particular experiment, whose unique id is 123.
1. Identify keyword associated with the filtering conditions by referring to the  <a href="#cols" title="cols" target="#cols">Data Format</a>. Since we need for particular experiment, we need an id that uniquely identifies an experiment, so the keyword we need is
<code>experiment_id</code>
<br>
2. Write down the single condition or the combination of conditions.
Since we know we have to retrieve all events with a particular experiment_id, the single condition will be 
<code> experiment_id = 123 </code>
<br>
3. replace actual values with '?'
So, now the condition becomes 
<code>experiment_id = ?</code>
<br>
4. Add it to the <a href="#skeletonRequest" title="skeletonRequest" target="#skeletonRequest">skeletonRequest</a>
So, now the request skeleton JSON looks like this

```javascript
{
"query": 
    {
     "criteria": "experiment_id=?",
     "values":[]
    },
"order":"",
"group":"",
"limit":"",
"select":[] 
}
```


Optional: No.<br>

## <a name="part2">Query->Values</a>
<br>
Let us try to filter the data with respect to one particular experiment, whose unique id is 123.<br>
The value for each of the ? in Query->Criteria, is specified in this part Query->Values. <br>
1. Identify the Data Type of the keyword with '?' specified in Query->Criteria.
In this example the data type of the keyword experiment_id is <code> number </code>
2. If it is a number we can specify it without double quotes. If it is a string, we need to specify the value with double quotes. Date format should be in the format "2017/03/29 06:42:44"
Since the data type for experiment_id is number, now we have <code>123</code>
3. Add it to the <a href="#skeletonRequest" title="skeletonRequest" target="#skeletonRequest">skeletonRequest</a>
So, now the request skeleton JSON looks like this

```javascript
{
"query": 
    {
     "criteria": "experiment_id=?",
     "values":[123]
    },
"order":"",
"group":"",
"limit":"",
"select":[] 
}
```

## <a name="part3">Order</a>
<br>
Let us try to filter the data with respect to one particular experiment, whose unique id is 123 and order it by each participants response time, earliest first<br>
1. Identify the key word associated with participants response time by referring to <a href="#cols" title="cols" target="#cols">Data Format</a>
Since we need response time of each participant, keyword we need would be <code>response_time</code>
2. Do we need ascending or the descending order. Ascending is the default. 
Here since we need earliest first, we need to add <code>response_time asc</code>
3. Add it to the <a href="#skeletonRequest" title="skeletonRequest" target="#skeletonRequest">skeletonRequest</a>
So, now the request skeleton JSON looks like this

```javascript
{
"query": 
    {
     "criteria": "experiment_id=?",
     "values":[123]
    },
"order":"response_time asc",
"group":"",
"limit":"",
"select":[] 
}
```
Other examples
* <code> "order":"who" </code>-> Orders by the participant email for each event in ascending
* <code> "order":"who desc" </code>-> Orders by the participant email for each event in descending
* <code> "order":"who desc, response_time asc" </code>-> Orders by the participant  email in descending, and within each email, it will order by response time ascending.

Optional: Yes. If no ordering is specified, Ordering might vary each time for the same request. <br>

## <a name="part4">Group</a>
<br>
Let us try to get all distinct responses for a variable 'question1' along with the number of times that response occurred<br>
1. Identify the key words associated with answer, question by referring to <a href="#cols" title="cols" target="#cols">Data Format</a>
Since we need question and answer, keywords we need would be <code>experiment_id, text, answer</code>
2. Identify the grouping strategy
Here since we need to group the records based on the answer provided by the participant for a specific question, we need to group by <code>answer</code>
3. Identify aggregate function
Here since we need count of all people who have answered a specific value for a specific question, the aggregate function we need is  <code>count(*)</code>
4.Add it to the <a href="#skeletonRequest" title="skeletonRequest" target="#skeletonRequest">skeletonRequest</a>
So, now the request skeleton JSON looks like this

```javascript
{
"query": 
    {
     "criteria": "experiment_id=? and text=?  ",
     "values":[123,"inputname"]
    },
"order":"",
"group":"answer",
"limit":"",
"select":["answer", count(*)] 
}
```
Optional: Yes. 
<br>
## <a name="part5">Limit</a>
<br>
This is where we specify the number of records we need at a time. If we have a huge record set, we can also batch requests in this format. <br>
Let us try to filter the data with respect to one particular experiment, whose unique id is 123 and order it by each participants response time, and retrieve 100 records at a time<br>
1. Identify the key word associated with participants response time by referring to <a href="#cols" title="cols" target="#cols">Data Format</a>
Since we need response time of each participant, keyword we need would be <code>response_time</code>
2. Do we need ascending or the descending order. Ascending is the default. 
Here since we need earliest first, we need to add <code>response_time asc</code>
3. Identify the number of records needed in each request. 
Here, we need 100. we need to add <code>100</code>
4. Add it to the <a href="#skeletonRequest" title="skeletonRequest" target="#skeletonRequest">skeletonRequest</a>
So, now the request skeleton JSON looks like this

```javascript
{
"query": 
    {
     "criteria": "experiment_id=?",
     "values":[123]
    },
"order":"response_time asc",
"group":"",
"limit":"100",
"select":[] 
}
```
Other examples
* <code> "limit" : "100" </code> -> limit to the first 100 records<br>
* <code> "limit" : "100, 0"</code> -> limit to the first 100 records (0 based counting, record 0 to record 99 will be returned) <br>
* <code> "limit" : "100, 100" </code> -> limit to 100 records but starting from position 100  ( record 100 to record 199 will be returned) <br>
* <code> "limit" : "100, 200" </code> -> limit to 100 records but starting from position 200 ( record 200 to record 299 will be returned)<br>
Each output will correspond to a record. If there are 4 questions answered in an event, there will be four records returned.<br>

Optional: Yes. If no limit is specified, It will load all records. If it is a huge experiment, we might end up in a request taking longer.
<br>
## <a name="part6">Select</a>
<br>
When you need to retrieve all the information on an event, then choose the value '*' for the Select request component. If we need specific information on an event, then choose the list of keywords separated by comma "," as value for the Select request component.
Let us try to filter the data with respect to one particular experiment, whose unique id is 123 and order it by each participants response time, earliest first. Let us get only the participant email and repsonse time<br>
1. Identify the key word associated with participants email and response time by referring to <a href="#cols" title="cols" target="#cols">Data Format</a>
Since we need email and response time of each participant, keyword we need in Select would be <code>who, response_time</code>
2. Do we need ascending or the descending order.
Here since we need earliest first, value we need in order would be <code>response_time asc</code>
3. Identify if we need explicit projection or all values for an event. 
   If specific columns,
   Here we need only participant email and response time, so the values we need to add for select are <code>"who","response_time"</code> 
   If we need all data, value we need to add for select is <code> * </code>
4. Add it to the <a href="#skeletonRequest" title="skeletonRequest" target="#skeletonRequest">skeletonRequest</a>
So, now the request skeleton JSON looks like this

```javascript
{
"query": 
    {
     "criteria": "experiment_id=?",
     "values":[123]
    },
"order":"response_time asc",
"group":"",
"limit":"",
"select":["who","response_time"] 
}
```

Optional: Yes. Default format will be value '*'.
<br>

## <a name="mappingDQRequestAndSQLQuerySelect">Mapping of DataQuery Request and SQL Select Query</a>
<table>
<tr>
<th>Feature</th>
<th>Data Query Request Component</th>
<th>SQL Select Query</th>
</tr>
<tr>
<td rowspan="2">Filter</td>
<td>Query->Criteria</td>
<td>where clause or the search conditions</td>
</tr>
<tr>
<td>Query->Values</td>
<td>where clause values of the search conditions</td>
</tr>
<tr>
<td>Order</td>
<td>order</td>
<td>order by clause</td>
</tr>
<tr>
<td>Limit</td>
<td>limit</td>
<td>limit clause</td>
</tr>
<tr>
<td>Group</td>
<td>group</td>
<td>group by clause</td>
</tr>
<tr>
<td>Projection</td>
<td>select</td>
<td>Select list</td>
</tr>
</table>

## <a name="cols">Data Format</a>
<table>
<th>Description</th><th>key word</th><th>Data Type</th>
<tr><td>The unique id we store for each of the events </td><td>id</td><td>number</td></tr>
<tr><td>The unique id used to collect this data</td><td>experiment_id</td><td>number</td></tr>
<tr><td>participant email (anonymized) </td><td>who</td><td>string</td></tr>
<tr><td>The date and time when the event reaches the paco server (in UTC zone)</td><td>when</td><td>string</td></tr>
<tr><td>Client used to record the data</td><td>app_id</td><td>string</td></tr>
<tr><td>Version of the paco client app</td><td>paco_version</td><td>string</td></tr>
<tr><td>Name of the experiment </td><td>experiment_name</td><td>string</td></tr>
<tr><td>Name of the experiment group </td><td>group_name</td><td>string</td></tr>
<tr><td>The date and time when the client recorded this data</td><td>response_time</td><td>string</td></tr>
<tr><td>The version of the experiment that has been used to record this event </td><td>experiment_version</td><td>string</td></tr>
<tr><td>The timezone of the client used to record this data (Responses from the web form may be inaccurate) </td><td>client_timezone</td><td>string</td></tr>
<tr><td>joined status of a participant in the experiment </td><td>joined</td><td>number</td></tr>
<tr><td>Variable name in the experiment</td><td>text</td><td>string</td></tr>
<tr><td>The answer from participant</td><td>answer</td><td>string</td></tr>

</table>

<br>
## <a name="examples">Examples</a>
### Custom Responses
<table>
<tr>
<th>SNo</th>
<th>Example Scenario</th>
<th>Request</th>
<th>Response</th>
</tr>
<tr>
<td>1</td>
<td>Get first thousand participant emails</td>
<td><code>
{"select":["who"], "query": {"criteria": "experiment_id=?  ","values":[6013856]}, "group":"who","limit":"1000,0"}
 </code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>2 </td>
<td> Get latest response time</td>
<td><code>
{"select":["response_time"], "query": {"criteria": "experiment_id=?  ","values":[6013856]},"order": "response_time desc","limit":"1"}
</code></td>
<td>resp1</td>
</tr>
<tr>
<td>3 </td>
<td>  Get earliest response time 
</td>
<td><code>
{"select":["response_time"], "query": {"criteria": "experiment_id=?  ","values":[6013856]},"order": "response_time asc","limit":"1"}
</code></td>
<td>resp1</td>
</tr>
<tr>
<td>4 </td>
<td>  Get joined status and time for all participants</td>
<td><code>
{"select":["who","response_time"], "query": {"criteria": "experiment_id=? and joined=?  ","values":[6013856,1]},"order": "response_time desc"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>5 </td>
<td> Get all responses for 1 question for all participants</td>
<td><code>
{"select":["who","answer"], "query": {"criteria": "experiment_id=? and text=?  ","values":[6013856,"inputname"]},"order": "response_time asc","limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>6 </td>
<td>  Get all distinct responses for 1 question along with the number of times that response occurred</td>
<td><code>
{"select":["answer", count(*)], "query": {"criteria": "experiment_id=? and text=?  ","values":[6013856,"inputname"]},"group":"answer","limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>7 </td>
<td>  Get all distinct questions</td>
<td><code>
{"select":["text"], "query": {"criteria": "experiment_id=?","values":[6013856]},"group":"text","limit":"1000"}
</code>
<br>(or)
<br><code>
{"select":["distinct text"], "query": {"criteria": "experiment_id=?","values":[6013856]},"limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>8 </td>
<td>  Get all probable answers for all question for all users</td>
<td><code>
{"select":["text", "answer"], "query": {"criteria": "experiment_id=?","values":[6013856]},"group":"text,answer","limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>9 </td>
<td>  Get number of responses where the answer is on or after a particular date and time</td>
<td><code>
{"select":["count(*)","answer"], "query": {"criteria": "experiment_id=? and text=? and answer=? and response_time>?","values":[6013856,"inputname","tt","2017/03/29 06:42:44"]},"group":"text","limit":"1000"}
</code>
</td><td>resp1</td></tr>
<tr><td>
10 </td><td>  Get number of total events so far
</td><td><code>
{"select":["count(*)"], "query": {"criteria": "experiment_id=?","values":[6013856]},"limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>11 </td>
<td>  Get total number of outputs so far</td>
<td><code>
{"select":["count(*)"], "query": {"criteria": "experiment_id=?","values":[6013856]},"order":"answer","limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>
<tr>
<td>12</td>
<td>  Get the users who have responded today</td>
<td><code>
{"select":["who, count(*)"], "query": {"criteria": "experiment_id=? and response_time>?","values":[6013856,"2017/08/24 06:42:44"]},"group":"who","limit":"1000"}
</code>
</td>
<td>resp1</td>
</tr>