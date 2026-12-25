## Running Keycloak as a Systemd Service

ဒီ Lab မှာတော့ Keycloak ကို Manual Run လုပ်နေတဲ့ပုံစံကနေ systemd Service အဖြစ် ပြောင်းလဲပြီး Server Boot တက်တာနဲ့ အလိုအလျောက် Start ဖြစ်အောင် လုပ်ကြမယ်။
## Step 1 - Create a Dedicated System User
ပထမဆုံး Keycloak အတွက် သီးသန့် Linux User တစ်ခု ဖန်တီးပါမယ်။
```bash
sudo groupadd --system keycloak

sudo useradd --system \
  --gid keycloak \
  --home-dir /opt/keycloak \
  --no-create-home \
  --shell /usr/sbin/nologin \
  keycloak
```
### ဘာကြောင့် Dedicated User ဆောက်ရတာလဲ?
ဥပမာ လက်ရှိ Keycloak ကို root user နဲ့ Run ထားတယ်ဆိုပါစို့။

Application တစ်ခုမှာ Security Vulnerability ဖြစ်သွားရင် Root Permission ရထားတဲ့အတွက် Server တစ်ခုလုံးကို ထိခိုက်နိုင်ပါတယ်။

ဒါကြောင့် Application တစ်ခုချင်းစီအတွက် သီးသန့် User ဆောက်ပေးတာပါ။

-   `--system` - System Account အဖြစ် ဖန်တီးမယ်။
-   `--gid keycloak` - Keycloak Group ကို Primary Group အဖြစ် သတ်မှတ်မယ်။
-   `--home-dir` - Home Directory သတ်မှတ်မယ်။
-   `--no-create-home` - Home Directory အသစ် မဖန်တီးဘူး။
-   `--shell /usr/sbin/nologin` - ပုံမှန် Login ဝင်လို့မရအောင် လုပ်မယ်။

အောက်ပါအတိုင်း စစ်ကြည့်လို့ရပါတယ်
```bash
id keycloak
getent passwd keycloak
```

## Step 2 — Move Keycloak to /opt
အရင် Lab မှာ Download လုပ်ပြီး Extract လုပ်ထားတဲ့ Directory က keycloak-26.8.4 ဖြစ်ပါတယ်။

အဲဒီ Directory ကို /opt/keycloak အဖြစ် ရွှေ့ပါမယ်။

မူလ Directory ရှိတဲ့နေရာမှာ Run ပါ။

```bash
sudo mv keycloak-26.8.4 /opt/keycloak
```

### ဘာကြောင့် /opt ကို သုံးတာလဲ?
Linux Directory Structure အရ /opt က Optional / Third-party Software တွေ Install လုပ်ဖို့ အသုံးပြုတဲ့နေရာပါ။


## Step 3 — Change Ownership
အခု Keycloak Directory ကို Root က ပိုင်ဆိုင်နေသေးပါတယ်။

Keycloak Service ကို keycloak User နဲ့ Run မှာဖြစ်တဲ့အတွက် Ownership ပြောင်းပေးရပါမယ်။

```bash
sudo chown -R keycloak:keycloak /opt/keycloak
```
### chown -R ဆိုတာဘာလဲ?
-   `chown` - Change Ownership
-   `-R` - Recursive (Directory အောက်က File နဲ့ Subdirectory အားလုံး)
-   `keycloak:keycloak` - User:Group

စစ်ကြည့်ပါ
```bash
ls -ld /opt/keycloak
```

ဒီအဆင့်က အရေးကြီးပါတယ်။

Service ကို keycloak User နဲ့ Run နေတဲ့အချိန်မှာ Root ပိုင် File တွေကို Write လုပ်လို့မရရင် Permission Denied Error ဖြစ်နိုင်ပါတယ်။

## Step 4 — Build Keycloak as Dedicated User
အရင် Lab မှာ Build လုပ်ထားပေမဲ့ အခု Dedicated User နဲ့ Build ပြန်လုပ်ပါမယ်။
```bash
sudo -u keycloak /opt/keycloak/bin/kc.sh build
```
### sudo -u ဆိုတာဘာလဲ?
ပုံမှန်ဆိုရင် -
```bash
sudo command
```
ဆိုတာ Root Permission နဲ့ Command Run တာပါ။
ဒါပေမဲ့ -
```bash
sudo -u keycloak command
```
ဆိုရင် keycloak User အဖြစ် Command Run တာဖြစ်ပါတယ်။

ဒီလိုလုပ်ခြင်းအားဖြင့် Build လုပ်ထားတဲ့ Files တွေကိုလည်း Keycloak User က ပိုင်ဆိုင်စေပါတယ်။

## Step 5 — Create Command Symlink
Keycloak Application တစ်ခုလုံးကို အဲဒီမှာမထားဘဲ Command ကို လွယ်လွယ်ကူကူ ခေါ်သုံးနိုင်ဖို့ Symlink တစ်ခု ဖန်တီးပါမယ်။

```bash
sudo ln -s /opt/keycloak/bin/kc.sh /usr/local/bin/kc
```
အခုဆိုရင် ဘယ် Directory မှာပဲ ရှိနေပါစေ -
```bash
kc --version
```
လို့ Run လို့ရပါပြီ။

ဒီနေရာမှာ မှတ်ထားရမှာက -
-   `/opt/keycloak` - Actual Application Directory
-   `/usr/local/bin/kc` - Application ကို လှမ်းခေါ်ဖို့ Symlink

## Step 6 — Create systemd Service File
Keycloak အတွက် Service File ဖန်တီးပါမယ်။
```bash
sudo nano /etc/systemd/system/keycloak.service
```
အောက်က Configuration ကို ထည့်ပါ။
```bash

[Unit]
Description=Keycloak Identity and Access Management
After=network.target

[Service]
Type=exec

User=keycloak
Group=keycloak

WorkingDirectory=/opt/keycloak

ExecStart=/opt/keycloak/bin/kc.sh start --http-host=0.0.0.0 --http-enabled=true --hostname-strict=false --optimized

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Nano Save လုပ်ရန် -
- Ctrl + O - Save
- Enter - Confirm Filename
- Ctrl + X - Exit

## Step 7 — Reload systemd
Service File အသစ် ဖန်တီးလိုက်ပြီဆိုရင် systemd ကို Configuration အသစ် ပြန်ဖတ်ခိုင်းရပါမယ်။
```bash
sudo systemctl daemon-reload
```
သတိထားရန် - daemon-reload က Service ကို Restart လုပ်တာမဟုတ်ပါဘူး။

## Step 8 — Start Keycloak Service
အခု Keycloak ကို systemd ကနေ စတင်ပါမယ်။
```bash
sudo systemctl start keycloak
```
Status စစ်ပါ။
```bash
sudo systemctl status keycloak
```

## Step 9 — Enable Service at Boot
အခု Service ကို Start လုပ်ထားပေမဲ့ Server Restart လုပ်လိုက်ရင် အလိုအလျောက် ပြန်တက်မှာ မဟုတ်သေးပါဘူး။

အဲဒါကြောင့် Enable လုပ်ရပါမယ်။

```bash
sudo systemctl enable --now keycloak
```

ပြီးရင် စစ်ကြည့်ပါ။
```bash
sudo systemctl is-enabled keycloak
```

## Step 10 — Check Keycloak Logs
Production Server တွေမှာ Service Run နေတယ်ဆိုတာထက် Error ဖြစ်ရင် ဘယ်လို Debug လုပ်မလဲဆိုတာ ပိုအရေးကြီးပါတယ်။

Keycloak Logs ကြည့်ဖို့ -

```bash
sudo journalctl -u keycloak
```

နောက်ဆုံး Logs တွေကိုပဲ ကြည့်ချင်ရင် -

```bash
sudo journalctl -u keycloak -n 50
```

Live Logs ကြည့်ချင်ရင် -

```bash
sudo journalctl -u keycloak -f
```

ဒီနေရာမှာ -
- journalctl - systemd Journal Logs ကို ဖတ်မယ်။
- -u keycloak - Keycloak Service ရဲ့ Logs ကိုပဲ ရွေးမယ်။
- -n 50 - နောက်ဆုံး Log ၅၀ ကြောင်းပြမယ်။
- -f - New Logs တွေကို Real-time ကြည့်မယ်။
ထွက်ချင်ရင် Ctrl + C နှိပ်ပါ။


## Security Notes ⚠️

ဒီ Lab မှာတော့ HTTP ကို အသုံးပြုထားပါတယ်။ လက်တွေ့ Production မှာတော့ အောက်ပါအချက်တွေ လိုအပ်ပါတယ်။
- HTTPS/TLS ကို Configure လုပ်ရန်။
- PostgreSQL လို Production Database အသုံးပြုရန်။
- Firewall မှာ လိုအပ်တဲ့ Port တွေကိုသာ ဖွင့်ရန်။
- Admin Account ရဲ့ Password ကို လုံခြုံစွာ ထိန်းသိမ်းရန်။
- 0.0.0.0 နဲ့ HTTP ကို Public Internet ပေါ် တိုက်ရိုက်မဖွင့်ရန်။
နောက်ထပ် သတိထားစရာတစ်ခုက sslRequired=NONE က Master Realm ရဲ့ SSL Requirement ကို ပိတ်ထားတာဖြစ်ပါတယ်။ Production မှာ ဒီလို Configuration မထားသင့်ပါဘူး။