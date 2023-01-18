Unlike most API mocking tools, BeeRock makes the creation of HTTP responses highly dynamic by letting you write python expressions that can be embedded within the JSON response itself. Before you can modify the responses, you will of course need to add the service first, please see the [Quickstart guide](https://github.com/namigop/BeeRock/wiki/Quickstart-Guide) on how to do that

Once, the service is added, select the route you would like to edit.  The editor contains 3 panels (shown below), _Filter Panel, Response Panel and Variables Panel_

<img src="https://user-images.githubusercontent.com/1221711/211962382-e9a6c45e-b38b-4f74-920a-505ace34da65.png" alt="drawing" width="1024px"/>


### Embedded python expressions

<img src="https://user-images.githubusercontent.com/1221711/211964276-4e260107-9820-4ee2-9d34-700e482197f2.png" alt="drawing" width="1024px"/>

1) You can use `Variables` within the python one-line expressions

`Note that the "id" field is Pascal-cased to "Id" when accessed from the python expression`

2) You can write some logic that uses these variables
 
3) You can also call .NET libraries

`BeeRock uses IronPython (3.x) and as such it has access to .NET libraries.  This is quite useful for .NET programmers who are not that familiar with python standard libraries`
 
