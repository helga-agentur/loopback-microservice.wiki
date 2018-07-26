[Loopback Docs](http://apidocs.loopback.io/loopback-datasource-juggler/#modelbuilder-prototype-defineproperty)

The difference between `defineProperty` and `extendModel` is that `defineProerty` registers the property on the datasource and the model whereas `extendModel` only registers the property on the model. If the property is registered on the datasource the loopback connector will query for that field so it needs to exist in the DB.


```
// defineProperty variant
const model;

model.defineProperty('proppertyName', { type: String });

```

Refs: https://github.com/strongloop/loopback-datasource-juggler/blob/2d76947c07193f41374ffca1a9991b3a23d6c565/lib/model.js#L370

```
// extendModel varinat
const { modelName, modelBuilder } = model;


modelBuilder.extendModel(modelName, {
    propertyName: String,
});
Model.registerProperty(translationKey);


```
Refs: https://github.com/strongloop/loopback-datasource-juggler/blob/2d76947c07193f41374ffca1a9991b3a23d6c565/lib/model-builder.js#L772