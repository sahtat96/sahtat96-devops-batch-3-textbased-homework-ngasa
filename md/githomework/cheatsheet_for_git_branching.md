## Cheat Sheet for Git Branching

### Step 1 - Problem

Online Learning Website တစ်ခု တည်ဆောက်နေတယ်လို့ စဉ်းစားကြည့်ပါ။

Team မှာ Developer သုံးယောက်ရှိပါတယ်။

-  Developer A - Course List

-  Developer B - Student Registration

-  Developer C - Lesson Player

Developer အားလုံးက `main` Branch တစ်ခုတည်းပေါ်မှာ အလုပ်လုပ်နေရင် မပြီးသေးတဲ့ Feature တွေနဲ့ အဆင်သင့်ဖြစ်နေတဲ့ Code တွေ ရောထွေးသွားနိုင်ပါတယ်။

ဒါကြောင့်  Developer တစ်ယောက်ချင်းစီက ကိုယ့် Feature အတွက် သီးခြား Development လမ်းကြောင်းတစ်ခု လိုအပ်လာပါတယ်။ 

Feature တစ်ခုချင်းစီကို သီးခြားခွဲပြီး ဘယ်လိုအလုပ်လုပ်မလည်း။ လိုအပ်တဲ့ အခါ အဲဒီ လမ်းကြောင်းတွေကြား ဘယ်လိုပြောင်းလဲမလည်း။

### Step 2 - Concept 

Git Branch ဆိုတာ Commit တစ်ခုကို ညွှန်ပြထားတဲ့ ရွှေ့လျားနိုင်သော Pointer တစ်ခုဖြစ်ပါတယ်။

Git Branching နဲ့ပါတ်သက်ပြီး သိထားသင့်တဲ့ Concept သုံးခုရှိပါတယ်။

### 1. Branch
Development လုပ်နေတဲ့ Commit History ရဲ့ နောက်ဆုံး Commit ကို ညွှန်ပြထားတဲ့ Pointer ဖြစ်ပါတယ်။

### 2. HEAD
လက်ရှိအလုပ်လုပ်နေတဲ့ Branch ကို ညွှန်ပြထားတဲ့ Reference ဖြစ်ပါတယ်။

### 3. Branch Pointer 
Branch ပေါ်မှာ Commit အသစ်တစ်ခု ဖန်တီးလိုက်တိုင်း အဲ့ဒီ Branch Pointer က နောက်ဆုံး Commit ဆီ ရွှေ့သွားပါတယ်။

### Step 3 - Lab Start
### 1.  Git Repository ဖန်တီးမယ်။
```bash
mkdir shopping-store-lab
cd shopping-store-lab
git init -b main
```
### 2.  ပထမဆုံး Commit ဖန်တီးမယ်။
```bash
echo "Online Shopping Store" > shop.txt

git add shop.txt
git commit -m "Initial commit"
```
### 3.  Commit History စစ်ဆေးမယ်။
```bash
git log --oneline --graph --all
```

```bash
* f3d1d98 (HEAD -> main) Initial commit
```
ဒီနေရာမှာ `HEAD` က `main` Branch ကိုညွှန်ပြနေပြီး `main` က ပထမဆုံး Commit ကို ညွှန်ပြနေပါတယ်။

### Step 4 - Create Branch

### Problem
Developer A က Product Page ကို `main` Branch နဲ့ သီးခြားခွဲပြီး Development လုပ်ချင်ပါတယ်။

### Lab 1 - Create Branch
Branch အသစ်တစ်ခုဖန်တီးမယ်။
```bash
git branch feature-product
```
```bash
git branch
```
```bash
  feature-product
* main
```
ဒီမှာ * က လက်ရှိအသုံးပြုနေတဲ့ Branch ကို ဖော်ပြတာဖြစ်ပါတယ်။

`feature-product` Branch အသစ်ဖန်တီးပြီးဖြစ်ပေမဲ့ လက်ရှိ `HEAD` က `main` Branch မှာပဲ ရှိနေပါသေးတယ်။

Branch ဖန်တီးပြီး တစ်ခါတည်းပြောင်းချင်ရင် - 
```bash
git switch -c feature-cart
```
### Step 5 - Switch Branch
### Problem
Developer A က Product Page ကို စတင်ရေးသားဖို့ `feature-product` Branch ကိုပြောင်းဖို့လိုအပ်ပါတယ်။
### Lab 2 - Switch Branch
```bash
git switch feature-product
```
Product Page အတွက် Commit အသစ်ဖန်တီးမယ်။

```bash
echo "Product page" >> shop.txt

git add shop.txt
git commit -m "Add product page"
```
Commit History ကြည့်မယ်။
```bash
git log --oneline --graph --all
```
```bash
* e22fcfa (HEAD -> feature-product) Add product page
* f3d1d98 (main, feature-cart) Initial commit
```
ဒီအချိန်မှာ `feature-product` Branch က Commit အသစ်ဆီ ရွေ့သွားပြီး `main` နဲ့ `feature-cart`  Branch က မူလ Commit မှာပဲ ရှိနေပါတယ်။

### Step 6 - List & Inspect Branches
Git Repository ထဲမှာရှိတဲ့ Branch တွေနဲ့ Commit History ကို အောက်ပါ Command တွေနဲ့ စစ်ဆေးနိုင်ပါတယ်။

`git branch` - Local Branch တွေကို ကြည့်ရန်။

`git branch -a` - Local နဲ့ Remote-tracking Branch တွေကိုကြည့်ရန်။

`git branch -r` - Remote-tracking Branch တွေကို ကြည့်ရန်။

`git branch -v` - Branch တွေရဲ့ နောက်ဆုံး Commit ကြည့်ရန်။

`git branch --show--current` - လက်ရှိ Branch နာမည်ကြည့်ရန်။

`git log --oneline --graph --all` -	Commit Graph ကြည့်ရန်

### Step 7 - Reaname & Delete Branch

### Problem 
Development လုပ်နေစဉ် Branch အမည်ကို ပြောင်းချင်တာ ဒါမှမဟုတ် အသုံးမလိုတော့တဲ့ Branch ကို ဖျက်ချင်တာမျိုးရှိနိုင်ပါတယ်။

### Lab 3 - Reaname Branch
လက်ရှိ Branch ကို အမည်ပြောင်းမယ်။

```bash
git branch -m feature-products
```

ဒီ Command က လက်ရှိ feature-product Branch ကို feature-products ဆိုပြီး အမည်ပြောင်းပေးပါတယ်။

အမည်ပြောင်းပြီးကြောင်း စစ်ဆေးမယ်။

```bash
git branch
```

```bash
  feature-cart
* feature-products
  main
```

### Lab 4 - Delete Branch
`main` Branch ကို ပြန်ပြောင်းမယ်။

```bash
git switch main
```

Branch ဖျက်မယ်။

```bash
git branch -d feature-products
```
လက်ရှိ Lab မှာ feature-products ရဲ့ Commit ကို main ထဲ Merge မလုပ်ရသေးတဲ့အတွက် Git က ဖျက်ခွင့်မပေးနိုင်ပါဘူး။

Merge မလုပ်ရသေးတဲ့ Branch ကို အတင်းဖျက်ချင်ရင် —

```bash
git branch -D feature-products
```

သတိပြုရန်: -D က Merge မလုပ်ရသေးတဲ့ Commit တွေကို ဆုံးရှုံးနိုင်စေတဲ့အတွက် သတိထားအသုံးပြုသင့်ပါတယ်။

### Step 8 - Local Branch & Remote Branch
### Problem
Developer A က Product Page ကို သူ့ Computer မှာ Development လုပ်ပြီးပါပြီ။

Developer B က Developer A ရေးထားတဲ့ Code ကို သူ့ Computer မှာ ရယူပြီး ဆက်လက် Development လုပ်ချင်ပါတယ်။

ဒီလို Developer တွေကြား Code တွေမျှဝေနိုင်ဖို့ Local Branch နဲ့ Remote Branch ကို အသုံးပြုကြပါတယ်။

### Concept 
### 1.   Local Branch    

Local Branch ဆိုတာ ကိုယ့် Computer ထဲက Git Repository မှာရှိတဲ့ Branch ဖြစ်ပါတယ်။

```bash
git branch feature-products
```
Local Branch မှာ ဖန်တီးထားတဲ့ Commit တွေက Remote Repository ဆီ အလိုအလျောက် ရောက်သွားမှာ မဟုတ်ပါဘူး။

### 2.  Remote Branch
Remote Branch ဆိုတာ GitHub, GitLab လို Remote Repository ပေါ်မှာရှိတဲ့ Branch ဖြစ်ပါတယ်။

Developer တွေက Local မှာ Development လုပ်ထားတဲ့ Commit တွေကို Remote Repository ဆီ Push လုပ်ပြီး တခြား Developer တွေနဲ့ မျှဝေနိုင်ပါတယ်။

### 3. Remote-tracking Branch

Remote-tracking Branch ဆိုတာ Remote Branch ရဲ့ နောက်ဆုံးသိရှိထားတဲ့ အခြေအနေကို Local Repository ထဲမှာ မှတ်သားထားတဲ့ Reference ဖြစ်ပါတယ်။ 

```bash
origin/main
origin/feature-products
```

ဒီမှာ origin က Remote Repository ရဲ့ နာမည်ဖြစ်ပြီး origin/main က Remote ပေါ်က main Branch ရဲ့ နောက်ဆုံးသိရှိထားတဲ့ Commit ကို ကိုယ်စားပြုပါတယ်



