## Deploying a Node.js Application on AWS EC2 using Bun and systemd

## 1. Prepare the Deployment Repository
Local Machine မှာ Original Repository ကို Clone လုပ်ပါ။
```bash
git clone https://github.com/khantnaingset-kns/personal-finance-manager-flameops.git

cd personal-finance-manager-flameops
```
Commit History ကို စစ်ပါ။
```bash
git log --reverse --oneline
```
Initial Commit ကို Checkout လုပ်ပါ။
```bash
git switch --detach <first commit>
```
Deployment အတွက် Branch အသစ် ဖန်တီးပါ။
```bash
git switch -c initial-deployment
```
GitHub မှာ personal-finance-manager-deployment ဆိုတဲ့ Private Repository အသစ်တစ်ခု ဖန်တီးပါ။

[personal-finance-manager-deployment](https://github.com/sahtat96/personal-finance-manager-deployment)

```bash
git remote -v
```
Remote URL ကို ပြောင်းပါ။
```bash
git remote set-url origin git@github.com:YOUR_USERNAME/personal-finance-manager-deployment.git
```
```bash
git remote -v
```
Branch ကို Push လုပ်ပါ။
```bash
git push -u origin initial-deployment
```
## 2. Configure GitHub Deploy Key on EC2
EC2 Instance ထဲကို SSH ဝင်ပြီး GitHub Private Repository ကို Access လုပ်ဖို့ SSH Key ဖန်တီးပါ။
```bash
ssh-keygen -t ed25519 -C "ec2-personal-finance-manager"
```
Default Location ကို အသုံးပြုပါ။
```bash
/home/ubuntu/.ssh/id_ed25519
```
Public Key ကို ကြည့်ပါ။
```bash
cat ~/.ssh/id_ed25519.pub
```
GitHub Repository ထဲမှာ -

Settings → Deploy keys → Add deploy key

Deploy Key ဆိုတာ Server တစ်ခုက GitHub Repository တစ်ခုကို SSH အသုံးပြုပြီး Access လုပ်နိုင်ဖို့ အသုံးပြုတဲ့ SSH Key ဖြစ်ပါတယ်။

Title: EC2-Personal-Finance-Manager

Key: အပေါ်က Public Key

Allow write access: မဖွင့်ပါနှင့်။

Read-only Deploy Key အဖြစ် သိမ်းပါ။

SSH Connection ကို စမ်းသပ်ပါ။

```bash
ssh -T git@github.com
```
```bash
You've successfully authenticated, but GitHub does not provide shell access.
```
## 3. Install Bun
Bun ကို Ubuntu User အောက်မှာ Install လုပ်ပါ။
```bash
curl -fsSL https://bun.sh/install | bash
```
Shell Configuration ကို ပြန်ဖတ်ပါ။
```bash
source ~/.bashrc
```
Version စစ်ပါ။
```bash
bun --version
```
Bun Executable ကို systemd က အသုံးပြုနိုင်ဖို့ System-wide Location ဖြစ်တဲ့ /usr/local/bin မှာ Copy လုပ်ပါ။
```bash
sudo install -m 755 ~/.bun/bin/bun /usr/local/bin/bun
```
စစ်ဆေးပါ။
```bash
/usr/local/bin/bun --version
```

## 4. Create a Dedicated Linux User

Application အတွက် သီးသန့် Linux User တစ်ခု ဖန်တီးပါ။
```bash
sudo useradd --system \
  --user-group \
  --home-dir /var/lib/financeapp \
  --create-home \
  --shell /usr/sbin/nologin \
  financeapp
```
စစ်ဆေးပါ။
```bash
id financeapp
```
### ဘာကြောင့် Dedicated User သုံးတာလဲ?

Application ကို Root User နဲ့ Run မယ့်အစား သီးသန့် User နဲ့ Run ခြင်းအားဖြင့် Application ရဲ့ Permission ကို ကန့်သတ်နိုင်ပြီး Security ပိုကောင်းစေပါတယ်။

## 5. Clone Application into /opt
အရင်ဆုံး Ubuntu User ရဲ့ Home Directory ထဲမှာ Repository ကို Clone လုပ်ပါ။
```bash
git clone -b initial-deployment git@github.com:YOUR_USERNAME/personal-finance-manager-deployment.git
```
ပြီးရင် Application Directory ကို /opt အောက်သို့ ရွှေ့ပါ။
```bash
sudo mv personal-finance-manager-deployment /opt/financeapp
```

### 6. Change Application Ownership

Application ကို financeapp User နဲ့ Run မှာဖြစ်တဲ့အတွက် Directory တစ်ခုလုံးရဲ့ Ownership ကို ပြောင်းပါ။
```bash
sudo chown -R financeapp:financeapp /opt/financeapp
```
စစ်ဆေးပါ။
```bash
ls -ld /opt/financeapp
```

### ဘာကြောင့် /opt ကို သုံးတာလဲ?

/opt က Third-party Application Software တွေထားရှိဖို့ သင့်တော်တဲ့ Linux Directory ဖြစ်ပါတယ်။ Application Files တွေကို User ရဲ့ Home Directory နဲ့ သီးခြားခွဲထားနိုင်ပါတယ်။

## 7. Install Dependencies and Build Application

Application ရဲ့ package.json ကို စစ်ပြီး build နဲ့ start:prod Scripts တွေရှိကြောင်း အတည်ပြုပါ။

```bash
cat /opt/financeapp/package.json
```
Dependencies Install လုပ်ပါ။
```bash
sudo -u financeapp bun install
```
Production Build ထုတ်ပါ။
```bash
sudo -u financeapp bun run build
```
စစ်ဆေးပါ။
```bash
ls -la /opt/financeapp/dist/
```
### Development vs Production

-   bun run dev - Development အတွက် အသုံးပြုတယ်။

-   bun run build - Production အတွက် Build ထုတ်တယ်။

-   bun run start:prod - Production Application ကို Run တယ်။

## 7. Test Application Manually

systemd Service မဖန်တီးခင် Dedicated User နဲ့ Application ကို စမ်းသပ်ပါ။

```bash
sudo -u financeapp bun run start:prod
```

နောက်ထပ် Terminal တစ်ခုဖွင့်ပြီး API ကို စမ်းသပ်ပါ။

```bash
curl http://localhost:3000/categories
```

```bash
[]
```
အောင်မြင်ရင် Ctrl + C နှိပ်ပြီး Manual Process ကို ရပ်ပါ။

## 9. Create a systemd Service
Service File ဖန်တီးပါ။
```bash
sudo nano /etc/systemd/system/financeapp.service
```
အောက်ပါ Configuration ကို ထည့်ပါ။
```bash
[Unit]
Description=Personal Finance Manager Application
After=network.target

[Service]
Type=simple
User=financeapp
Group=financeapp

WorkingDirectory=/opt/financeapp
Environment=HOME=/var/lib/financeapp
Environment=NODE_ENV=production

ExecStart=/usr/local/bin/bun run start:prod

Restart=on-failure
RestartSec=5

[Install]
WantedBy=multi-user.target
```

Save လုပ်ရန် -

-   Ctrl + O → Save

-   Enter → Confirm

-   Ctrl + X → Exit

## 10. Start and Enable Service
systemd ကို Configuration အသစ် ပြန်ဖတ်ခိုင်းပါ။
```bash
sudo systemctl daemon-reload
```
Service ကို Start လုပ်ပြီး Boot မှာ Auto Start ဖြစ်ဖို့ Enable လုပ်ပါ။
```bash
sudo systemctl enable --now financeapp
```
Status စစ်ဆေးပါ။
```bash
sudo systemctl status financeapp
```
```bash
ubuntu@ip-172-31-19-239:/opt/financeapp$ sudo systemctl status financeapp
● financeapp.service - Personal Finance Manager Application
     Loaded: loaded (/etc/systemd/system/financeapp.service; enabled; preset: e>
     Active: active (running) since Wed 2026-12-30 00:18:43 UTC; 51s ago
 Invocation: c9ab7eedec4141c4b768cc2752cbb823
   Main PID: 3247 (bun)
      Tasks: 5 (limit: 627)
     Memory: 33.6M (peak: 39.3M)
        CPU: 600ms
     CGroup: /system.slice/financeapp.service
             ├─3247 /usr/local/bin/bun run start:prod
             └─3248 node dist/main.js

Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
Dec 30 00:18:43 ip-172-31-19-239 bun[3248]: [Nest] 3248  - 12/30/2026, 12:18:43>
lines 1-22/22 (END)
```

## 11. Verify Application
Localhost ကနေ API ကို စမ်းသပ်ပါ။
```bash
curl http://localhost:3000/categories
```
Port 3000 ကို Listen လုပ်နေသလား စစ်ပါ။
```bash
sudo ss -lntp | grep ':3000'
```
External Network ကနေ စမ်းသပ်ဖို့ Application က 0.0.0.0 မှာ Listen လုပ်ထားဖို့လိုပါတယ်။

EC2 Security Group မှာလည်း လိုအပ်တဲ့ Inbound Rule ရှိရပါမယ်။

```bash
curl http://YOUR_EC2_PUBLIC_IP:3000/categories
```

Production မှာတော့ Nginx Reverse Proxy နဲ့ HTTPS အသုံးပြုပြီး Application Port ကို Public Internet ကနေ တိုက်ရိုက်မဖွင့်ထားတာ ပိုသင့်တော်ပါတယ်။

## 12. Monitor Application Logs
Application Error တွေကို Debug လုပ်ဖို့ systemd Logs ကြည့်ပါ။
```bash
sudo journalctl -u financeapp -n 50
```
Live Logs ကြည့်ရန် -
```bash
sudo journalctl -u financeapp -f
```
ထွက်ရန် Ctrl + C နှိပ်ပါ။
