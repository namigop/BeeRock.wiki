Unlike most API mocking tools, BeeRock makes the creation of HTTP responses highly dynamic by letting you write python expressions that are can be embedded within the JSON response itself. Before you can modify the responses, you of course need to add the service first, please see the [Quickstart guide](https://github.com/namigop/BeeRock/wiki/Quickstart-Guide)

Once, the service is added, select the route you would like to edit.  The editor contains 3 panels (shown below), _Filter Panel, Response Panel and Variables Panel_

<img src="https://user-images.githubusercontent.com/1221711/211962382-e9a6c45e-b38b-4f74-920a-505ace34da65.png" alt="drawing" width="1024px"/>


### Option 1 :  Embedded python expressions

<img src="https://user-images.githubusercontent.com/1221711/211964276-4e260107-9820-4ee2-9d34-700e482197f2.png" alt="drawing" width="1024px"/>

1) You can access variables within the python one-line expressions

`Note that the "id" field is Pascal-cased to "Id" when accessed from the python expression`

2) You can write some logic 
3) You can also call .NET libraries

### Option 2 : Loading from files
//TODO

### Option 3 : Loading from dynamically from multiple files
//TODO
