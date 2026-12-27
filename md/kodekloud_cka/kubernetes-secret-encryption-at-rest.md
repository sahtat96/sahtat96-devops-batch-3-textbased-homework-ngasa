## Kubernetes Secret Encryption at Rest

## ရည်ရွယ်ချက် (What are we learning?)

Kubernetes Secret တွေကို etcd ထဲမှာ သိမ်းဆည်းတဲ့အခါ ပုံမှန်အားဖြင့် Base64 Encoding ပဲ လုပ်ထားတာဖြစ်ပြီး Encryption မဟုတ်ပါဘူး။

ဒါကြောင့် etcd storage ကို တိုက်ရိုက်ဝင်ကြည့်နိုင်သူတစ်ယောက်က Secret Data ကို ဖတ်နိုင်တဲ့ အန္တရာယ်ရှိပါတယ်။

ဒီ Lab ရဲ့ ရည်ရွယ်ချက်က etcd ထဲမှာ သိမ်းထားတဲ့ Secret တွေကို Encrypt လုပ်ဖို့ပါ။

## 1. Preparation
### Step 1: Install etcdctl

`etcd-client` ကို Install လုပ်ပြီး etcdctl အသုံးပြုနိုင်အောင် ပြင်ဆင်မယ်။

```bash
apt-get update
apt-get install etcd-client -y
```

```bash
etcdctl --version
```

### Step 2: Create a Kubernetes Secret

Kubernetes Secret တစ်ခု ဖန်တီးမယ်။

```bash
kubectl create secret generic my-secret \
  --from-literal=key1=supersecret
  ```

  ```bash
  kubectl get secret my-secret
  ```

  ```bash
  kubectl describe secret my-secret
  ```

  `kubectl get secret -o yaml` နဲ့ `Base64 Encoded Value` ကို ကြည့်မယ်။

  ```bash
  kubectl get secret my-secret -o yaml
  ```

  ### Step 3: Decode Base64

  `base64 --decode` နဲ့ ပြန်ဖတ်ကြည့်မယ်။

  ```bash
  echo "c3VwZXJzZWNyZXQ=" | base64 --decode
  ```

### သတိပြုရန်

Base64 ဟာ Encoding သာဖြစ်ပြီး Security အတွက် လုံလောက်တဲ့ Encryption မဟုတ်ပါဘူး။

## 2. Inspect etcd Storage
### Step 1: Check Kubernetes Components

`kube-system` ထဲက Kubernetes Components တွေကို စစ်ဆေးမယ်။

```bash
kubectl get pods -n kube-system
```

### Step 2: Check etcd Certificates

`etcd` Certificates တွေကို ရှာမယ်။

```bash
ls /etc/kubernetes/pki/etcd
```

### Step 3: Read Secret Directly from etcd

`etcdctl get` နဲ့ Secret ကို etcd ထဲက တိုက်ရိုက်ဖတ်မယ်။

```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret
```

### Step 4: Inspect Raw Data

`hexdump -C` နဲ့ Raw Data ကို ကြည့်မယ်။

```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret | hexdump -C
```

### သိထားရမယ့်အချက်

Kubernetes Secret တွေကို etcd ထဲမှာ /registry/secrets/namespace/secret-name ဆိုတဲ့ Key Path နဲ့ သိမ်းဆည်းပါတယ်။

## 3. Configure Encryption at Rest

### Step 1: Generate an Encryption Key
AES-CBC အတွက် 32-byte Encryption Key တစ်ခု Generate လုပ်မယ်။

```bash
head -c 32 /dev/urandom | base64
```

### Step 2: Create Encryption Configuration

`EncryptionConfiguration` YAML ဖိုင် ဖန်တီးမယ်။

```bash
mkdir -p /etc/kubernetes/enc
```

```bash
vi /etc/kubernetes/enc/enc.yaml
```

`aescbc` Provider နဲ့ Encryption Key ကို သတ်မှတ်မယ်။

`identity: {}` ကို Fallback Provider အဖြစ် ထည့်ထားမယ်။

```bash
apiVersion: apiserver.config.k8s.io/v1
kind: EncryptionConfiguration
resources:
  - resources:
      - secrets
    providers:
      - aescbc:
          keys:
            - name: key1
              secret: <BASE 64 ENCODED SECRET>
      - identity: {}
```

```bash
cat /etc/kubernetes/enc/enc.yaml
```
### အရေးကြီး

`identity: {}` က Encryption မလုပ်ဘဲ သိမ်းဆည်းခြင်းကို ဆိုလိုပါတယ်။ Provider အစီအစဉ်မှာ `aescbc` ကို အရင်ထားရတာကြောင့် Encryption ကို ဦးစားပေးအသုံးပြုမှာပါ။
## 4. Configure kube-apiserver

`kube-apiserver` ကို Encryption Configuration အသုံးပြုနိုင်အောင် ပြင်ဆင်မယ်။

### Step 1: Backup Existing Manifest

`Backup Manifest` – မူလ Configuration ကို Backup လုပ်မယ်။

```bash
cp /etc/kubernetes/manifests/kube-apiserver.yaml \
   /etc/kubernetes/manifests/kube-apiserver.yaml.backup
```

### Step 2: Edit kube-apiserver Manifest

```bash
vi /etc/kubernetes/manifests/kube-apiserver.yaml
```
#### A. Add Encryption Argument
`Command Argument` `– --encryption-provider-config` ထည့်မယ်။

`command` အောက်ရှိ Arguments တွေထဲမှာ ထည့်ပါ။
```bash
- --encryption-provider-config=/etc/kubernetes/enc/enc.yaml  
```

#### B. Add Volume Mount

Volume Mount & HostPath – Encryption YAML ဖိုင်ကို API Server Container ထဲ Mount လုပ်မယ်။

`volumeMounts` အောက်မှာ ထည့်ပါ။

```bash
- name: enc                           # add this line
  mountPath: /etc/kubernetes/enc      # add this line
  readOnly: true                      # add this line
```
#### C. Add HostPath Volume

`volumes` အောက်မှာ ထည့်ပါ။

```bash
- name: enc                             # add this line
  hostPath:                             # add this line
    path: /etc/kubernetes/enc           # add this line
    type: DirectoryOrCreate             # add this line
  
```

### သတိထားရန်

ဒီ YAML သုံးပိုင်းကို သက်ဆိုင်ရာနေရာမှာ Indentation မှန်အောင် ထည့်ပါ။ volumeMounts နဲ့ volumes ကို မှားထည့်မိရင် API Server Start မဖြစ်နိုင်ပါဘူး။

[Visit Kubernetes Documentation](https://kubernetes.io/docs/tasks/administer-cluster/encrypt-data/)

Documentation မှာသွားပြီး copy ယူထည့်တာကို recommand ပေးပါတယ်။

### Step 3: Verify API Server

```bash
crictl pods
```
`kube-api server` restart ပြန်ဖြစ်သွားပြီးဆို ခုန ကထည့်ထားတဲ့ configuration တွေ မှန်မမှန် ပြန်စစ်ကြည့်ပါ။
```bash
ps -aux | grep kube-api | grep "encryption-provider-config"
```

## 5. Verify Encryption

### Step 1: Create a New Secret

Secret အသစ်တစ်ခု ဖန်တီးမယ်။

```bash
kubectl create secret generic my-secret-2 \
  --from-literal=key2=topsecret
```

### Step 2: Check Secret in Kubernetes

`kubectl get secret` နဲ့ ပုံမှန်အတိုင်း ဖတ်လို့ရကြောင်း စစ်မယ်။

```bash
kubectl get secret my-secret-2 -o yaml
```

### Step 3: Check Secret in etcd

`etcdctl get` နဲ့ `etcd` ထဲက Data ကို ပြန်ကြည့်မယ်။

အရင်လို ဖတ်လို့မရတော့ဘဲ Encryption လုပ်ထားတဲ့ Data ဖြစ်ကြောင်း စစ်ဆေးမယ်။

```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret-2
```

```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret-2 | hexdump -C
```

## Encrypt Existing Secrets

Encryption at Rest ကို Configure လုပ်ပြီး kube-apiserver Restart ဖြစ်သွားတာနဲ့ နောက်ပိုင်းမှာ Create လုပ်တဲ့ Secret အသစ်တွေကိုသာ Encryption လုပ်ပေးမှာ ဖြစ်ပါတယ်။

အရင်ကတည်းက etcd ထဲမှာ သိမ်းထားတဲ့ Secret တွေကတော့ အလိုအလျောက် Encrypt မဖြစ်သေးပါဘူး။

ဒါကြောင့် ရှိပြီးသား Secret တွေအားလုံးကို Encryption ပြန်လုပ်ဖို့ လိုအပ်ပါတယ်။

### Step 1: Check Existing Secret
အရင်က ဖန်တီးထားတဲ့ my-secret ကို etcd ထဲမှာ ပြန်စစ်ကြည့်မယ်။

```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret
```

ဒီ Secret ကို Encryption Configuration မထည့်ခင် ဖန်တီးထားတာဖြစ်လို့ etcd ထဲမှာ Plaintext Data အဖြစ် ရှိနေနိုင်ပါသေးတယ်။

### Step 2: Re-encrypt All Existing Secrets

`kubectl get secrets --all-namespaces -o json` နဲ့ Cluster ထဲမှာရှိတဲ့ Secret အားလုံးကို ရယူမယ်။

ပြီးရင် kubectl replace -f - နဲ့ Kubernetes API Server ဆီ ပြန်ပို့ပြီး Update လုပ်မယ်။

```bash
kubectl get secrets --all-namespaces -o json | kubectl replace -f -
```

### Step 3: Verify Existing Secret Encryption
အရင်က ဖန်တီးထားတဲ့ my-secret ကို etcd ထဲမှာ ပြန်စစ်ကြည့်မယ်။

```bash
ETCDCTL_API=3 etcdctl \
  --cacert=/etc/kubernetes/pki/etcd/ca.crt \
  --cert=/etc/kubernetes/pki/etcd/server.crt \
  --key=/etc/kubernetes/pki/etcd/server.key \
  get /registry/secrets/default/my-secret
```