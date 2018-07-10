[Loopback Docs](http://apidocs.loopback.io/loopback-datasource-juggler/#modelclass-registerproperty)

```
// The Loopback Model (access inside an operation hook)
const { Model } = ctx;
const { modelName, modelBuilder } = Model;


modelBuilder.extendModel(modelName, {
    propertyName: String,
});
Model.registerProperty(translationKey);

```