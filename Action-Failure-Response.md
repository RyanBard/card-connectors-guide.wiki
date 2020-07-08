An action request to the connector can fail for various reasons. When the response status to the action is 4xx
 (client error) connector can optionally include a body to give more information to the user. 
 
The JSON schema for action failure response can be found [here](https://vmware-samples.github.io/card-connectors-guide/#schema/action-failure-response-schema.json)

Here is an example.

Let's say that a Concur card that was delivered to user has an "Approve" action. The action is to approve the
corresponding expense report in Concur. It will fail if the submitter has recalled the expense report. In this case 
response status to the action can be 404 and a body can be like below:

```
 {
    "title":"Failed to approve Internet expense.",
    "error_message":"The expense report you are trying to approve is no longer present.",
    "actions":[
       {
          "label":"Open all pending approvals in Concur",
          "primary":true,
          "remove_card_on_completion": true,
          "url":{
             "href":"https://www.concursolutions.com/approvalsportal.asp"
          }
       }
    ]
 }
```


