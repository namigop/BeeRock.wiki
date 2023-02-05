Within a single mocked endpoint, it is possible to create multiple rules to handle different testing scenarios.  Each rule is configured with one or more `When Conditions` that is executed everytime an HTTP request is received.  Each condition should return a boolean `True or False`  The first rule whose When conditions returned TRUE is executed.

Steps to configure rules

1. Click on the vertical `...`, then click on the `plus` button.  You can rename the rule as needed
   ![image](https://user-images.githubusercontent.com/1221711/216824512-e334dc77-6525-4c01-b765-db0b716034b0.png)

2. By default, a newly created rule returns "False" i.e. it will not get matched. For the rule to be of use, change the condition to the correct boolean expression.  For example, in the screenshot below, the response as defined in Rule 2 will be only be sent if the petId is greater than 42
    
   ![image](https://user-images.githubusercontent.com/1221711/216825043-734e0c3b-0316-4eef-9ca9-9442260dd546.png)


`Note: Please ensure that you also modify the When Condition of other rules, particularly the Default rule which is hardcoded to True.`
   
3.  To test that the rule is matching correctly, invoke the endpoint using an HTTP client like Postman.  If the rule is executed, it's foreground color will change to green (as can be seen in the screenshot in the above step).  Additionally, the log window (upper left) also shows which rule was matched against the incoming http request

     ![image](https://user-images.githubusercontent.com/1221711/216825280-58a71f17-72a8-4441-bb0c-f3c3dfc78765.png)
