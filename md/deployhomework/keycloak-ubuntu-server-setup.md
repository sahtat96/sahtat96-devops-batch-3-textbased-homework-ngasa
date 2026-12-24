## Installing and Configuring Keycloak 26.8.4 on Ubuntu Server

## Step 1 - Ubuntu Update
```bash
sudo apt update && sudo apt upgrade -y 
```
-  `apt update`  - Ubuntu Repository တွေကနေ နောက်ဆုံး Package Information တွေကို ရယူတယ်။
-   `apt upgrade` - ရှိပြီးသား Packages တွေကို ရရှိနိုင်တဲ့ Version အသစ်တွေအဖြစ် Upgrade လုပ်တယ်။
-   `-y` - Confirmation မေးလာရင် Yes အလိုအလျောက်ပေးတယ်။
-   `&&` - ပထမ Command အောင်မြင်မှ ဒုတိယ Command ကို ဆက်လုပ်တယ်။

## Step 2 - Install OS level dependencies
```bash
sudo apt install -y openjdk-25-jdk wget unzip curl
```
-   `openjdk-25-jdk` -  Keycloak ကို Run ဖို့ Java။
-   `wget` -    Keycloak ZIP ကို Download လုပ်ဖို့။
-   `unzip` - ZIP File ဖြည်ဖို့။
-   `curl` - HTTP Request နဲ့ Server ကို စမ်းသပ်ဖို့

Install ပြီးရင် java version ကို စစ်ကြည့်ပါ။
```bash
java --version
```
## Step 3 - Download Keycloak 26.8.4
keycloak ကို wget နဲ့ zip file downlaod ချလိုက်ပါမယ်
```bash
sudo wget https://github.com/keycloak/keycloak/releases/download/26.8.4/keycloak-26.8.4.zip
``` 
ပြီးတာနဲ့ unzip နဲ့ zip file ကို ဖြည်ချလိုက်ပါမယ်
```bash
unzip keycloak-26.8.4.zip
```
နောက်ပြီးတော့ keycloak directory ထဲကို ဝင်ပြီးတော့ version စစ်မယ်။
```bash
cd keycloak-26.8.4

bin/kc.sh --version
```

## Step 4 - Bootstrap Admin User
အရင်ဆုံး Password ကို Environment Variable အဖြစ် သတ်မှတ်ပါ။
```bash
export PASSWORD=1234
```
ပြီးရင် Admin User ဖန်တီးပါ။
```bash
bin/kc.sh bootstrap-admin user --username=admin --password:env=PASSWORD
```
### ဘာကြောင့်လုပ်ရတာလဲ?

Keycloak ကို စတင်စီမံခန့်ခွဲဖို့ Admin Account လိုအပ်ပါတယ်။ ဒီ Command က Initial Temporary Admin Account ကို ဖန်တီးပေးတာပါ။
-   `bootstrap-admin` - Initial Admin ဖန်တီးခြင်း။
-   `user` -   User Account ဖန်တီးခြင်း။
-   `--username=admin` -  Username သတ်မှတ်ခြင်း။ 
-   `--password:env=PASSWORD` - Environment Variable ထဲက Password ယူသုံးခြင်း။

## Step 5 - Start Keycloak Development Server
```bash
bin/kc.sh start-dev --http-host 0.0.0.0 --http-enabled true
```
-   `start-dev` - Development Mode
-   `--http-host 0.0.0.0` - Network Interface အားလုံးမှာ Listen လုပ်မယ်။
-   `--http-enabled true` - HTTP ကို Enable လုပ်မယ်။

ပြီးရင် Browser မှာ အောက်ပါ Address ကို ဝင်ကြည့်နိုင်ပါတယ်။
```bash
http://YOUR_SERVER_IP:8080
```
ဒါပေမဲ့ https required လို့ပဲ keycloak ကပြနေဦးမှာပါ။

## Step 6 - Admin CLI Login
အောက် က command တွေကို terminal session အသစ်မှာ run ပါမယ်။
```bash
bin/kcadm.sh config credentials --server http://localhost:8080 --realm master --user admin
```
Password မေးလာရင် 1234 ထည့်ပါ။

### ဘာကြောင့် ဒီအဆင့်လုပ်ရတာလဲ?
Keycloak Server က Terminal 1 မှာ Run နေတာဖြစ်ပြီး၊ Terminal 2 ကနေ Server ကို စီမံခန့်ခွဲချင်လို့ပါ။

kcadm.sh ဆိုတာ Keycloak ကို Terminal ကနေ စီမံခန့်ခွဲနိုင်တဲ့ Admin CLI Tool ဖြစ်ပါတယ်။
-   `config credentials` - Admin Login Credentials သတ်မှတ်ခြင်း။
-   `--server` - Keycloak Server Address။
-   `--realm master` - Master Realm ကို ရွေးချယ်ခြင်း။
-   `user admin` - Admin Username နဲ့ Login ဝင်ခြင်း။

### Login အောင်မြင်ရင် ဘာဖြစ်မလဲ?
Keycloak က Authentication Token ကို ရယူပြီး CLI Configuration ထဲမှာ သိမ်းပေးပါတယ်။ ဒါကြောင့် နောက်ထပ် Admin Commands တွေ Run တဲ့အခါ Login ထပ်ဝင်စရာ မလိုတော့ပါဘူး။

```bash
bin/kcadm.sh get realms/master
```
Master Realm ရဲ့ Configuration ပြန်ရလာရင် Login အောင်မြင်ပါတယ်။

## Step 7 - Update Master Realm SSL Configuration
```bash
bin/kcadm.sh update realms/master -s sslRequired=NONE
```
### ဘာကြောင့်လုပ်ရတာလဲ?
Keycloak ရဲ့ Master Realm မှာ ပုံမှန်အားဖြင့် External Connection တွေအတွက် HTTPS လိုအပ်ပါတယ်။

Development Lab မှာ HTTP နဲ့ပဲ စမ်းသပ်ချင်တဲ့အတွက် HTTPS Requirement ကို NONE ပြောင်းပေးတာပါ။

-   `update` -  ရှိပြီးသား Configuration ကို ပြင်မယ်။
-   `realms/master` - Master Realm ကို ရွေးမယ်။
-   `-s` -  ပြင်ဆင်မယ့် Setting ကို သတ်မှတ်မယ်။
-   `sslRequired=NONE` - HTTPS မဖြစ်မနေလိုအပ်မှုကို ပိတ်မယ်။

ပြီးရင် development mode နဲ့ run ထားတာကို stop လိုက်ပါမယ်

## Step 8 — Build & Start Keycloak
အရင် build လုပ်ပြီး အောင်မြင်တာနဲ့ Production Mode မှာ Keycloak ကို တစ်ခါတည်း စတင်ပါမယ်။
```bash
bin/kc.sh build && bin/kc.sh start --http-host 0.0.0.0 --http-enabled=true --hostname-strict=false --optimized
```
-   `bin/kc.sh build` - Keycloak ကို Optimized Startup အတွက် ကြိုတင်ပြင်ဆင်ပေးတယ်။
-   `&&` -  Keycloak ကို Production Mode နဲ့ စတင်တယ်။
-   `--http-host 0.0.0.0` - Server ရဲ့ Network Interface အားလုံးကနေ HTTP Request လက်ခံမယ်။
-   `--http-enabled=true` - HTTP ကို ဖွင့်ပေးတယ်။
-   `--hostname-strict=false` - Hostname ကို တိတိကျကျ သတ်မှတ်ထားဖို့ တောင်းဆိုမှုကို ပိတ်တယ်။
-   `--optimized` - အရင် Build လုပ်ထားတဲ့ Configuration ကို အသုံးပြုပြီး စတင်တယ်။

### ဘာလို့ ဒီအဆင့်ကို လုပ်ရတာလဲ?

start-dev က Development အတွက်ဖြစ်ပြီး start က Production Mode အတွက်ဖြစ်ပါတယ်။ ဒီအဆင့်မှာ Development Mode ကနေ Production Mode Startup ပုံစံကို ပြောင်းစမ်းတာပါ။

Lab only
 ဒီ Command က HTTP ကို အသုံးပြုထားတာကြောင့် တကယ့် Production Environment မှာ HTTPS/TLS နဲ့ Database ကို သေချာပြင်ဆင်ဖို့ လိုပါတယ်။

## Next Lab — Running Keycloak as a systemd Service
ဒီ Lab မှာ Keycloak ကို Terminal Foreground ကနေ Run ထားတာဖြစ်ပါတယ်။ ဒီနည်းလမ်းက စမ်းသပ်လေ့လာဖို့ အဆင်ပြေပေမဲ့ တကယ့် Server Environment မှာ ရေရှည်အသုံးပြုဖို့ မသင့်တော်ပါဘူး။

နောက် Lab မှာ systemd Service အဖြစ် ပြောင်းလဲပြီး Background မှာ Run နိုင်အောင် လေ့လာပါမယ်။