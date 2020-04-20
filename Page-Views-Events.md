### Identifying Page

- Xenn.io Android SDK provides a method for sending basic page view event.

```
Xennio.eventing().pageView("PAGE_NAME_GOES_HERE");
```

- Extra parameters can also be added to message with following method.
```
Map<String,Object> customParameters = new HashMap<>();
customParameters.put("id","327832");
customParameters.put("entityName","Products");
customParameters.put("price", 320.0);
customParameters.put("currency", "USD");
Xennio.eventing().pageView("PAGE_NAME_GOES_HERE", customParameters);
```
 


| EventName     | Optional| Type |
| ------------- |:-------:|-----:|
| pageName      | false   |String|
| id            | false   |Any   |
| entityName    | false   |Any   |
