### Impressions Page

- Impressions should be used for storing visible entities after rendering like Banners, Products, etc..
- Xenn.io Android SDK provides a method for sending basic impression event.

```
Xennio.eventing().impression("PAGE_NAME_GOES_HERE");
```

- Extra parameters can also be added to message with following method.
```
Map<String,Object> customParameters = new HashMap<>();
customParameters.put("id","327832");
customParameters.put("entityName","Products");
customParameters.put("price", 320.0);
customParameters.put("currency", "USD");

Xennio.eventing().impression("PAGE_NAME_GOES_HERE", customParameters);
```

- Before sending custom parameters, it is suggested that creating a documentation for custom parameters like below.

| EventName     | Optional| Type  |
| ------------- |:-------:|------:|
| pageName      | false   |String |
| id            | true    |Any    |
| entityName    | true    |Any    |
| price         | true    |Double |
| currency      | true    |String | 

> Any kind of parameter can be added to payload. It is suggested that not provide static values or lookup values which will cause exceeding data size and plans.


