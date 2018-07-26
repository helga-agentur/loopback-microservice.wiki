[Loopback Docs](http://apidocs.loopback.io/loopback-datasource-juggler/#modelbuilder-prototype-defineproperty)

The difference between `defineProperty` and `extendModel` is that `defineProerty` registers the property on the datasource and the model whereas `extendModel` only registers the property on the model. If the property is registered on the datasource the loopback connector will query for that field so it needs to exist in the DB.


```
// defineProperty variant
const model;

model.defineProperty('proppertyName', { type: String });

```

```
// extendModel varinat
const { modelName, modelBuilder } = model;


modelBuilder.extendModel(modelName, {
    propertyName: String,
});
Model.registerProperty(translationKey);


```