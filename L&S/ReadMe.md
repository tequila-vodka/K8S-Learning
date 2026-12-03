

commands:

To deploy

```
kubectl apply -f .
```

Show labels
```
kubectl get pod --show-labels
```

Equality Selectors
```
kubectl get pod -l app=web
kubectl get pod -l app=api  
```



Set Based Selector
```
kubectl get pods -l 'env in (dev,qa)'
```



```

```



```

```