

1. Create a pod without volume. Create a text file by using exce command and write a message in it.

2. Delete pod and check the same file if it exists or not.

3. Terminal output
```suraj@Surajs-MacBook-Air Volumes % kuebctl get pods
zsh: command not found: kuebctl
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
no-volume-pod   1/1     Running   0          14s
suraj@Surajs-MacBook-Air Volumes % clear
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
no-volume-pod   1/1     Running   0          6m40s
suraj@Surajs-MacBook-Air Volumes % kubectl exec -it no-volume-pod -- sh -c 'mkdir -p /data && echo " Hi from no volume" > /data/message.txt'
suraj@Surajs-MacBook-Air Volumes % kubectl exec no-volume-pod -- cat /data/message.txt
 Hi from no volume
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
no-volume-pod   1/1     Running   0          40m
suraj@Surajs-MacBook-Air Volumes % kubectl delete no-volume-pod
error: the server doesn't have a resource type "no-volume-pod"
suraj@Surajs-MacBook-Air Volumes % kubectl delete pod no-volume-pod
pod "no-volume-pod" deleted from default namespace

suraj@Surajs-MacBook-Air Volumes % 
suraj@Surajs-MacBook-Air Volumes % kubectl get pods                
No resources found in default namespace.
suraj@Surajs-MacBook-Air Volumes % kubectl apply -f pod.yaml 
pod/no-volume-pod created
suraj@Surajs-MacBook-Air Volumes % kubectl get pods         
NAME            READY   STATUS              RESTARTS   AGE
no-volume-pod   0/1     ContainerCreating   0          2s
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
no-volume-pod   1/1     Running   0          32s
suraj@Surajs-MacBook-Air Volumes % kubectl exec no-volume-pod -- cat /data/message.txt
cat: can't open '/data/message.txt': No such file or directory
command terminated with exit code 1
suraj@Surajs-MacBook-Air Volumes % 
```


created 1 pod with 2 containers:- where checked how one files created in writer container can be viewed from reader container.

```
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
empty-dir       2/2     Running   0          4m52s
no-volume-pod   1/1     Running   0          177m
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c writer --
 sh -c 'echo "Hi from Writer">/shared/writer.txt'
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c writer -- cat /shared/writer.txt   
Hi from Writer
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c reader -- cat /shared/writer.txt
Hi from Writer
suraj@Surajs-MacBook-Air Volumes % 
```

Killing one caontienr to check if the files exists or not created by that c.

```
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c reader -- cat /shared/restart.txt
This is the proof this coantiners data is survided after the reboot
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c writer -- sh -c 'kill -TERM 1'
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS   AGE
empty-dir       1/2     Error     0          10m
no-volume-pod   1/1     Running   0          3h3m
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS    RESTARTS     AGE
empty-dir       2/2     Running   1 (7s ago)   10m
no-volume-pod   1/1     Running   0            3h3m
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c writer -- cat /shared/restart.txt
This is the proof this coantiners data is survided after the reboot
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c reader -- cat /shared/restart.txt
This is the proof this coantiners data is survided after the reboot
suraj@Surajs-MacBook-Air Volumes % 
```


deleted pod to check if the data is persisted or not

```
suraj@Surajs-MacBook-Air Volumes % kubectl delete pod empty-dir
pod "empty-dir" deleted from default namespace
^[[A^[[B%                                                             
suraj@Surajs-MacBook-Air Volumes % kubectl apply -f empty-dir.yaml 
pod/empty-dir created
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME            READY   STATUS              RESTARTS   AGE
empty-dir       0/2     ContainerCreating   0          4s
no-volume-pod   1/1     Running             0          3h5m
suraj@Surajs-MacBook-Air Volumes % kubectl exec empty-dir -c writer -- cat /shared/restart.txt
cat: can't open '/shared/restart.txt': No such file or directory
command terminated with exit code 1
```


create a memory in RAM - 
```
suraj@Surajs-MacBook-Air Volumes % kubectl apply -f memory-empty.yaml
pod/memory-empty created
suraj@Surajs-MacBook-Air Volumes % clear
suraj@Surajs-MacBook-Air Volumes % kubectl get pods                  
NAME           READY   STATUS    RESTARTS   AGE
memory-empty   1/1     Running   0          24s
suraj@Surajs-MacBook-Air Volumes % kubectl exec memory-empty -- df -hT /cache
Filesystem     Type   Size  Used Avail Use% Mounted on
tmpfs          tmpfs  2.0G     0  2.0G   0% /cache
suraj@Surajs-MacBook-Air Volumes % kubectl apply -f empty-dir.yaml           
pod/empty-dir created
suraj@Surajs-MacBook-Air Volumes % kubectl get pods                          
NAME           READY   STATUS              RESTARTS   AGE
empty-dir      0/2     ContainerCreating   0          3s
memory-empty   1/1     Running             0          2m
suraj@Surajs-MacBook-Air Volumes % kubectl exec memory-empty -- sh -c 'echo "THis is memory based file comming straight from the RAM.."> /cache/message.txt'
suraj@Surajs-MacBook-Air Volumes % kubectl exec memory-empty -- cat /cache/message.txt
THis is memory based file comming straight from the RAM..
suraj@Surajs-MacBook-Air Volumes % kubectl exec memory-empty -- df -hT /cache
Filesystem     Type   Size  Used Avail Use% Mounted on
tmpfs          tmpfs  2.0G  4.0K  2.0G   1% /cache
suraj@Surajs-MacBook-Air Volumes % 
```

create a host path and see if it is accessible via that node or not.

```
suraj@Surajs-MacBook-Air Volumes % kubectl get pods
NAME           READY   STATUS    RESTARTS   AGE
empty-dir      2/2     Running   0          24m
hostpath       1/1     Running   0          3m17s
memory-empty   1/1     Running   0          26m
suraj@Surajs-MacBook-Air Volumes % minikube ssh -p Node -n Node-m02 -- sudo cat /data/hostpath/message.txt
FROM THE HOST
suraj@Surajs-MacBook-Air Volumes % 
```