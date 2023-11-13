# Deploy the Layer7 Operator


The following command will deploy the Operator with all of it's required resources.

By default, the Layer7 Operator is namespaced meaning it will be deployed into your current namespace
```
kubectl apply -f https://github.com/CAAPIM/layer7-operator/releases/download/v1.0.4/bundle.yaml
```

If you would like to have the Layer7 Operator watch all namespaces use the following command. Namespaces are also customizable.
```
kubectl apply -f https://github.com/CAAPIM/layer7-operator/releases/download/v1.0.4/cw-bundle.yaml
```


