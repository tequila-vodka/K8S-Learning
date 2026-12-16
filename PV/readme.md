1. Create PV 
```
kubectl get pv          
NAME     CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS      CLAIM   STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
use-pv   1Gi        RWO            Retain           Available           manual         <unset>                          9m37s
```


2. create pvc for the pv

```
suraj@Surajs-MacBook-Air PV % kubectl get pv,pvc
NAME                      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/use-pv   1Gi        RWO            Retain           Bound    default/use-pvc   manual         <unset>                          20m

NAME                            STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/use-pvc   Bound    use-pv   1Gi        RWO            manual         <unset>                 16s
suraj@Surajs-MacBook-Air PV % 
```

PV was available in status before, but after PVC creation, the status is bound.
Also, under Claim tab we can see which pvc is claiming this pv.


3. create demo-pod for testing

```
kubectl get pv,pvc,pod
NAME                      CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM             STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
persistentvolume/use-pv   1Gi        RWO            Retain           Bound    default/use-pvc   manual         <unset>                          10s

NAME                            STATUS   VOLUME   CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
persistentvolumeclaim/use-pvc   Bound    use-pv   1Gi        RWO            manual         <unset>                 10s

NAME         READY   STATUS    RESTARTS   AGE
pod/pv-pod   1/1     Running   0          10s
```



POD - uses PVC
PVC - reqs storage
PV - provides storage