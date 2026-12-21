1. create a secret.

Type: general purpose default secret type

```
kubectl apply -f db-secret.yml 
secret/db-creds created
suraj@Surajs-MacBook-Air Secrets % kubectl get secrets           
NAME       TYPE     DATA   AGE
db-creds   Opaque   2      4s
```

2. decode to see password --

```
kubectl get secret db-creds \
        -o jsonpath='{.data.password}' | base64 --decode
admin22%                              
```

3. create pod and pass secretskeyref by mentioned each key.

```
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-env-pod -- printenv | grep -E 'DB_USERNAME'
DB_USERNAME=admin
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-env-pod -- printenv | grep -E 'DB_USERNAME|DB_PASSWORD'
DB_USERNAME=admin
DB_PASSWORD=admin22
suraj@Surajs-MacBook-Air Secrets % 
```

4. Pull all keys at once. 

Pod mentiones -- 
```
      envFrom:
        - secretRef: 
            name: db-creds
```

```
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-env-from-pod -- printenv | grep -E 'username|password' 
username=admin
password=admin22
```


5. Inject using a file.


```
suraj@Surajs-MacBook-Air Secrets % kubectl get pods
NAME                  READY   STATUS    RESTARTS   AGE
secret-env-from-pod   1/1     Running   0          10m
secret-env-pod        1/1     Running   0          52m
secret-vol-pod        1/1     Running   0          5s
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-vol-pod -- ls -la /etc/creds
total 4
drwxrwxrwt    3 root     root           120 Dec 21 22:39 .
drwxr-xr-x    1 root     root          4096 Dec 21 22:39 ..
drwxr-xr-x    2 root     root            80 Dec 21 22:39 ..2026_12_21_22_39_34.957915866
lrwxrwxrwx    1 root     root            31 Dec 21 22:39 ..data -> ..2026_12_21_22_39_34.957915866
lrwxrwxrwx    1 root     root            15 Dec 21 22:39 password -> ..data/password
lrwxrwxrwx    1 root     root            15 Dec 21 22:39 username -> ..data/username
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-vol-pod -- cat /etc/creds/password
admin22%                                                                                             
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-vol-pod -- cat /etc/creds/username
admin                                                                    
```

5. changing the secrets

changed the db-secret file

```
suraj@Surajs-MacBook-Air Secrets % kubectl get pods              
NAME                  READY   STATUS    RESTARTS   AGE
secret-env-from-pod   1/1     Running   0          13m
secret-env-pod        1/1     Running   0          55m
secret-vol-pod        1/1     Running   0          3m44s
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-vol-pod -- cat /etc/creds/password
admin22%                                                                                             
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-vol-pod -- cat /etc/creds/password
admin22%                                                                                             
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-env-pod -- cat /etc/creds/password
cat: can't open '/etc/creds/password': No such file or directory
command terminated with exit code 1
suraj@Surajs-MacBook-Air Secrets % kubectl apply -f db-secret.yml                        
secret/db-creds configured
suraj@Surajs-MacBook-Air Secrets % kubectl exec secret-vol-pod -- cat /etc/creds/password
newpass22%                   
```


reflects directly 

but for secret-env-pod we need to restart it to reflect


env var doesnt update

mounted file is updated reflected