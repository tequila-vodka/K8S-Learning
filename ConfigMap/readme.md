1. configmap to store non sensitive variables

```
kubectl describe cm app-config
kubectl get cm app-config
kubectl get cm app-config -o yaml
```


2. create pod and refe CM to take values from.

```
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods
NAME         READY   STATUS    RESTARTS   AGE
config-pod   1/1     Running   0          79s
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec config-pod -- printenv | grep -E 'APP_ENV|APP_NAME'

APP_ENV=dev
APP_NAME=core
suraj@Surajs-MacBook-Air ConfigMap % 
```

3. create another pod by using configMapRef 


```
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods
NAME               READY   STATUS    RESTARTS   AGE
config-pod         1/1     Running   0          6m2s
envfrom-demo-pod   1/1     Running   0          51s
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec envfrom-demo-pod -- print
env | grep -E 'APP_ENV|APP_NAME'
APP_ENV=dev
APP_NAME=core
suraj@Surajs-MacBook-Air ConfigMap % 
```
configMapKeyRefs - select a key from the dict
envFrom - it will import all vlaues present in that configMap

4. File based configMap
create pod filebased pod

```
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods
NAME               READY   STATUS    RESTARTS   AGE
cm-volume-pod      1/1     Running   0          8m31s
config-pod         1/1     Running   0          30m
envfrom-demo-pod   1/1     Running   0          24m
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec cm-volume-pod -- ls -la /env/myapp
total 12
drwxrwxrwx    3 root     root          4096 Dec 16 20:54 .
drwxr-xr-x    3 root     root          4096 Dec 16 20:54 ..
drwxr-xr-x    2 root     root          4096 Dec 16 20:54 ..2026_12_16_20_54_56.1365749758
lrwxrwxrwx    1 root     root            32 Dec 16 20:54 ..data -> ..2026_12_16_20_54_56.1365749758
lrwxrwxrwx    1 root     root            21 Dec 16 20:54 app.properties -> ..data/app.properties
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec cm-volume-pod -- cat  /env/myapp/app.properties
app.name=cart-api
app.environment=development
```

5. If ConfigMap is changed how it reflect or consumes the value

change the configmap file based - and check if the pdo is reflecting the same

```
NAME               DATA   AGE
app-config         2      41m
app-file-cfg       1      20m
kube-root-ca.crt   1      7h36m
suraj@Surajs-MacBook-Air ConfigMap % kubectl edit cm app-file-cfg   
configmap/app-file-cfg edited
suraj@Surajs-MacBook-Air ConfigMap % kubectl describe cm app-file-cfg
Name:         app-file-cfg
Namespace:    default
Labels:       <none>
Annotations:  <none>

Data
====
app.properties:
----
app.name=cart-api
app.environment=production

BinaryData
====

Events:  <none>
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods                
NAME               READY   STATUS    RESTARTS   AGE
cm-volume-pod      1/1     Running   0          11m
config-pod         1/1     Running   0          33m
envfrom-demo-pod   1/1     Running   0          27m
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec cm-volume-pod -- cat /env/myapp/app/properties
cat: can't open '/env/myapp/app/properties': No such file or directory
command terminated with exit code 1
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec cm-volume-pod -- cat /env/myapp/app.properties
app.name=cart-api
app.environment=production
```
NOTE - app is not udpated automatically

6. if passed as env variables - not udpated automatically in running pods.


```
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods
NAME               READY   STATUS    RESTARTS   AGE
cm-volume-pod      1/1     Running   0          16m
config-pod         1/1     Running   0          38m
envfrom-demo-pod   1/1     Running   0          32m
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec config-pod -- printenv | grep APP_ENV
APP_ENV=dev
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec config-pod -- printenv | grep APP_NAME
APP_NAME=core
suraj@Surajs-MacBook-Air ConfigMap % clear
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods                                   
NAME               READY   STATUS    RESTARTS   AGE
cm-volume-pod      1/1     Running   0          18m
config-pod         1/1     Running   0          39m
envfrom-demo-pod   1/1     Running   0          34m
suraj@Surajs-MacBook-Air ConfigMap % kubectl delete config-pod.yaml 
error: the server doesn't have a resource type "config-pod"
suraj@Surajs-MacBook-Air ConfigMap % kubectl delete -f config-pod.yaml
pod "config-pod" deleted from default namespace
suraj@Surajs-MacBook-Air ConfigMap % kubectl apply -f config-pod.yaml
pod/config-pod created
suraj@Surajs-MacBook-Air ConfigMap % kubectl get pods                 
NAME               READY   STATUS    RESTARTS   AGE
cm-volume-pod      1/1     Running   0          19m
config-pod         1/1     Running   0          15s
envfrom-demo-pod   1/1     Running   0          35m
suraj@Surajs-MacBook-Air ConfigMap % kubectl exec config-pod -- printenv | grep APP_NAME
APP_NAME=v2

```

7. create cm using cmd

```
kubectl create configmap cmd-config --from-literal=APP_NAME=cart-api
```


8. Immutable ConfigMap

create one cm and add tag immutable as true 

```
Please edit the object below. Lines beginning with a '#' will be ignored,
# and an empty file will abort the edit. If an error occurs while saving this file will be
# reopened with the relevant failures.
#
# configmaps "imm-config" was not valid:
# * data: Forbidden: field is immutable when `immutable` is set
#
apiVersion: v1
data:
  APP_ENV: development
immutable: true
kind: ConfigMap
```