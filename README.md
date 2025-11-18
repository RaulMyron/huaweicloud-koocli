# huaweicloud-koocli
Tries to help folks with the Huawei Cloud KooCli


```shell
hcloud configure show

# it will ask ak, sk and region (for br: sa-brazil-1)

hcloud configure set --connect-timeout=60 --read-timeout=120 --retry-count=3 
#ou
#hcloud configure set --connect-timeout=90 --read-timeout=180 --retry-count=5
```

```batch
hcloud configure show

# it will ask ak, sk and region (for br: sa-brazil-1)

hcloud configure set --connect-timeout=60 --read-timeout=120 --retry-count=3
#ou
#hcloud configure set --connect-timeout=90 --read-timeout=180 --retry-count=5
```
