## Understanding Init and Sidecar Containers in Kubernetes

### ရည်ရွယ်ချက် (What are we learning?)

Kubernetes မှာ Pod တစ်ခုအတွင်း Container အများကြီး ထည့်သွင်းအသုံးပြုနိုင်ပါတယ်။

ဒီ Lab မှာ Multi-Container Pod ရဲ့ Lifecycle ကို လေ့လာပြီး Init Container နဲ့ Native Sidecar Container တို့ရဲ့ ကွာခြားချက်ကို နားလည်အောင် လက်တွေ့စမ်းသပ်သွားပါမယ်။

လေ့လာမယ့် အကြောင်းအရာများ -

-   Multi-Container Pod

-   Container Restart Policy

-   Init Containers

-   Native Sidecar Containers

-   Container Lifecycle and Shutdown Behavior

## 1. Understanding Container Restart Policy

Multi-Container Pod တစ်ခုမှာ Container တစ်ခု Exit ဖြစ်သွားရင် Pod တစ်ခုလုံးကို Restart လုပ်တာမဟုတ်ပါဘူး။

Kubelet က သက်ဆိုင်ရာ Container ကိုသာ Restart Policy အတိုင်း ပြန်လည်စတင်ပေးပါတယ်။

### Restart Policy Types

-   Always - Container Exit ဖြစ်တိုင်း Restart လုပ်မယ်။
-   OnFailure - Non-zero Exit Code ဖြစ်မှ Restart လုပ်မယ်။
-   Never - Container ကို Restart မလုပ်ဘူး။

Default Restart Policy က Always ဖြစ်ပါတယ်။

#### Important
-   Restart Policy က Container တစ်ခုချင်းစီအပေါ် သက်ရောက်ပါတယ်။
-   Regular Init Containers တွေကလည်း Pod ရဲ့ Restart Policy ကို လိုက်နာပါတယ်။
-   Native Sidecar Containers တွေက သူတို့ရဲ့ restartPolicy: Always ကို အသုံးပြုပါတယ်။

## 2. Understanding Init Containers

Init Container ဆိုတာ Main Application Containers တွေ မစတင်ခင် ကြိုတင်အလုပ်လုပ်ပေးတဲ့ Container ဖြစ်ပါတယ်။

Init Container တစ်ခု အောင်မြင်စွာပြီးဆုံးမှ နောက် Init Container တစ်ခု စတင်ပါတယ်။

Init Containers အားလုံး အောင်မြင်စွာပြီးဆုံးသွားမှ Main Application Containers တွေ စတင်ပါတယ်။

### Init Container Lifecycle

1.  Init Container 1 စတင်မယ်။

2.  Init Container 1 အောင်မြင်စွာပြီးဆုံးမယ်။

3.  Init Container 2 စတင်မယ်။

4.  Init Container 2 အောင်မြင်စွာပြီးဆုံးမယ်။

5.  Main Application Containers တွေ စတင်မယ်။

### Common Use Cases:
-   Database Connection ရှိ၊ မရှိ စစ်ဆေးခြင်း။

-   Application မစခင် Configuration ပြင်ဆင်ခြင်း။

-   Required Files တွေ ပြင်ဆင်ခြင်း။

-   Permission တွေ သတ်မှတ်ပေးခြင်း။

## 3. Hands-on Lab: Init Containers

### Step 1: Generate Pod YAML

kubectl run အသုံးပြုပြီး Pod YAML ကို Generate လုပ်မယ်။

```bash 
kubectl run myapp-pod \
  --image=busybox:1.31 \
  --dry-run=client -o yaml \
  --command -- sleep 3600 > init-demo.yaml
```

### Step 2: Edit YAML

```bash
vi init-demo.yaml
```

အောက်ပါ Configuration ကို ထည့်ပါ။

```bash
apiVersion: v1
kind: Pod
metadata:
  name: myapp-pod
  labels:
    app: myapp
spec:
  initContainers:
    - name: init-myservice
      image: busybox:1.31
      command:
        - sh
        - -c
        - |
          echo "Checking myservice..."
          sleep 5
          echo "myservice check completed"

    - name: init-mydb
      image: busybox:1.31
      command:
        - sh
        - -c
        - |
          echo "Checking mydb..."
          sleep 5
          echo "mydb check completed"

  containers:
    - name: myapp-container
      image: busybox:1.31
      command:
        - sh
        - -c
        - echo "The app is running!" && sleep 3600
```

### Step 3: Create Pod

```bash
kubectl apply -f init-demo.yaml
```

### Step 4: Check Pod Status

```bash
kubectl get pods
```
Pod ရဲ့ အသေးစိတ်အချက်အလက်တွေကို ကြည့်မယ်။

```bash
kubectl describe pod myapp-pod
```

### Step 5: Check Init Container Logs

ပထမ Init Container ရဲ့ Logs ကို ကြည့်မယ်။

```bash
kubectl logs myapp-pod -c init-myservice
```

ဒုတိယ Init Container ရဲ့ Logs ကို ကြည့်မယ်။

```bash
kubectl logs myapp-pod -c init-mydb
```

### Step 6: Check Main Container Logs
 
```bash
kubectl logs myapp-pod -c myapp-container
```
#### Result: Init Containers နှစ်ခုလုံး အောင်မြင်စွာပြီးဆုံးပြီးမှ Main Application စတင်သွားတာကို တွေ့ရပါမယ်။

## 4. Understanding Native Sidecar Containers

Native Sidecar Container ဆိုတာ Init Container ရဲ့ Lifecycle Management ကို အသုံးပြုပြီး Main Application နဲ့အတူ Run နေတဲ့ Container ဖြစ်ပါတယ်။

Kubernetes v1.33 မှာ Native Sidecar Containers ကို Stable Feature အဖြစ် Support လုပ်ထားပါတယ်။

### How Native Sidecars Work

-   Main Application မစခင် Sidecar ကို စတင်ပေးတယ်။

-   Main Application နဲ့အတူ Run နေတယ်။

-   Main Application ပြီးဆုံးတဲ့အခါ Sidecar ကို နောက်ဆုံးမှ ရပ်ပေးတယ်။

Native Sidecar ကို initContainers အောက်မှာ restartPolicy: Always သတ်မှတ်ပြီး အသုံးပြုပါတယ်။

### Native Sidecar Configuration

```bash
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-example
spec:
  initContainers:
    - name: sidecar-logger
      image: busybox:1.31
      restartPolicy: Always
      command:
        - sh
        - -c
        - while true; do echo "Sidecar running"; sleep 10; done

  containers:
    - name: main-app
      image: busybox:1.31
      command:
        - sh
        - -c
        - echo "Main app starting"; sleep 60
```

#### Important: restartPolicy: Always က ဒီ Init Container ကို Native Sidecar အဖြစ် သတ်မှတ်ပေးပါတယ်။

## 5. Hands-on Lab: Native Sidecar Containers

### Step 1: Generate Pod YAML

```bash
kubectl run sidecar-demo \
  --image=busybox:1.31 \
  --dry-run=client -o yaml \
  --command -- sleep 60 > sidecar-demo.yaml
```

### Step 2: Edit YAML

```bash
vi sidecar-demo.yaml
```

အောက်ပါ Configuration ကို ထည့်ပါ။

```bash
apiVersion: v1
kind: Pod
metadata:
  name: sidecar-demo
spec:
  restartPolicy: Never
  initContainers:
    - name: sidecar-logger
      image: busybox:1.31
      restartPolicy: Always
      command:
        - sh
        - -c
        - while true; do echo "Sidecar running"; sleep 5; done

  containers:
    - name: main-app
      image: busybox:1.31
      command:
        - sh
        - -c
        - echo "Main app starting"; sleep 20
```

### Step 3: Create Pod
```bash
kubectl apply -f sidecar-demo.yaml
```

### Step 4: Check Pod Status

```bash
kubectl get pods
```
```bash
kubectl describe pod sidecar-demo
```

### Step 5: Check Sidecar Logs

```bash
kubectl logs sidecar-demo -c sidecar-logger
```

Sidecar Container က ၅ စက္ကန့်တိုင်း Log ထုတ်နေတာကို တွေ့ရပါမယ်။

### Step 6: Check Main Application Logs

```bash
kubectl logs sidecar-demo -c main-app
```

### Step 7: Observe Sidecar Shutdown

```bash
kubectl get pods -w
```

Main Application ရဲ့ sleep 60 ပြီးဆုံးသွားတဲ့အခါ Sidecar Container ကို Kubernetes က နောက်ဆုံးမှ ရပ်ပေးမှာဖြစ်ပါတယ်။

Result: Main Application နဲ့ Sidecar တို့ အတူတူ Run နေပြီး Main Application ပြီးဆုံးမှ Sidecar ရပ်သွားတာကို လေ့လာနိုင်ပါတယ်။

### 7. Cleanup

Lab ပြီးသွားရင် ဖန်တီးထားတဲ့ Pods တွေကို ဖျက်မယ်။

```bash
kubectl delete pod myapp-pod sidecar-demo
```

### 8. Important Notes

- Init Containers တွေဟာ သတ်မှတ်ထားတဲ့ အစီအစဉ်အတိုင်း တစ်ခုပြီးတစ်ခု Run ပါတယ်။
- Init Containers အားလုံး အောင်မြင်မှ Main Containers စတင်ပါတယ်။
- Regular Init Containers တွေဟာ အလုပ်ပြီးဆုံးရင် Exit ဖြစ်ပါတယ်။
- Native Sidecar တွေဟာ Main Application နဲ့အတူ Run နေပါတယ်။
- Native Sidecar ကို `initContainers` အောက်မှာ `restartPolicy: Always` သတ်မှတ်ပြီး အသုံးပြုပါတယ်။
- Pod ရဲ့ `restartPolicy` က Container တွေ Exit ဖြစ်တဲ့အခါ ဘယ်လိုပြုမူမလဲဆိုတာ သတ်မှတ်ပေးပါတယ်။
- Native Sidecar ရဲ့ Shutdown ဟာ Main Application Containers တွေ ပြီးဆုံးပြီးမှ ဖြစ်ပါတယ်။
- Pod ရဲ့ `restartPolicy: Always` ဖြစ်နေပါက Main Container အောင်မြင်စွာ Exit ဖြစ်သွားရင်တောင် ပြန်စနိုင်ပါတယ်။

## References
[Kubernetes Documentation - Init Containers](https://kubernetes.io/docs/concepts/workloads/pods/init-containers/)

[Kubernetes Documentation - Sidecar Containers](https://kubernetes.io/docs/concepts/workloads/pods/sidecar-containers/)

[Kubernetes Documentation - Pod Lifecycle](https://kubernetes.io/docs/concepts/workloads/pods/pod-lifecycle/)
