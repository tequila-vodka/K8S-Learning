1. Create storageclass.

check pvc

2. create pv 

and observer that pvc was autoamtcially created.

```
suraj@Surajs-MacBook-Air Storage % kubectl get pvc
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
dynamic-pvc   Bound    pvc-0a05bbbc-0e5e-4a56-b073-51ea6db24b93   1Gi        RWO            demo-storage   <unset>                 2m25s
suraj@Surajs-MacBook-Air Storage % kubectl get sc 
NAME                 PROVISIONER                RECLAIMPOLICY   VOLUMEBINDINGMODE   ALLOWVOLUMEEXPANSION   AGE
demo-storage         k8s.io/minikube-hostpath   Delete          Immediate           false                  2m27s
standard (default)   k8s.io/minikube-hostpath   Delete          Immediate           false                  6h29m
suraj@Surajs-MacBook-Air Storage % kubectl get pv
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                 STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
pvc-0a05bbbc-0e5e-4a56-b073-51ea6db24b93   1Gi        RWO            Delete           Bound    default/dynamic-pvc   demo-storage   <unset>                          2m16s
suraj@Surajs-MacBook-Air Storage % 

```

Notice that the Binding

3. create pod
create a file in /data/

delete the pod

check the pv and pvc status and bidning says bound.

then get the pod up again. 

check the same file if it persists or not 


4. Reclaim policy 

delete pod
check pv and pvc
delete pvc and see how pv was also deleted


```
suraj@Surajs-MacBook-Air Storage % kubectl delete -f dynamic-pod.yaml 
pod "dynamic-storage-pod" deleted from default namespace
suraj@Surajs-MacBook-Air Storage % kubectl get pv
NAME                                       CAPACITY   ACCESS MODES   RECLAIM POLICY   STATUS   CLAIM                 STORAGECLASS   VOLUMEATTRIBUTESCLASS   REASON   AGE
pvc-0a05bbbc-0e5e-4a56-b073-51ea6db24b93   1Gi        RWO            Delete           Bound    default/dynamic-pvc   demo-storage   <unset>                          14m
suraj@Surajs-MacBook-Air Storage % kubectl get pvc
NAME          STATUS   VOLUME                                     CAPACITY   ACCESS MODES   STORAGECLASS   VOLUMEATTRIBUTESCLASS   AGE
dynamic-pvc   Bound    pvc-0a05bbbc-0e5e-4a56-b073-51ea6db24b93   1Gi        RWO            demo-storage   <unset>                 14m
suraj@Surajs-MacBook-Air Storage % 
suraj@Surajs-MacBook-Air Storage % kubectl delete -f dynamic-pvc.yaml 
persistentvolumeclaim "dynamic-pvc" deleted from default namespace
suraj@Surajs-MacBook-Air Storage % kubectl get pvc                   
No resources found in default namespace.
suraj@Surajs-MacBook-Air Storage % kubectl get pv 
No resources found
suraj@Surajs-MacBook-Air Storage % 

```