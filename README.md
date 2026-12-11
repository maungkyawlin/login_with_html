# Git & GitHub အခြေခံ လေ့လာရန်

ဒီ project ကို Git နဲ့ GitHub ကို စတင်လေ့လာသူများအတွက် ရိုးရှင်းတဲ့ HTML/CSS personal blog နဲ့ login UI ဥပမာအဖြစ် ပြုလုပ်ထားပါတယ်။ Git မှာ ပြောင်းလဲမှုတွေကို သိမ်းဆည်းခြင်း၊ commit လုပ်ခြင်းနဲ့ GitHub သို့ push တင်ခြင်းတို့ကို လေ့ကျင့်နိုင်ပါတယ်။

## Project ထဲမှာ ပါဝင်တာများ

- Login, register နဲ့ forgot-password UI စာမျက်နှာများ
- `index.html` မှာ responsive personal blog home page
- `about.html` မှာ blog ရေးသူနဲ့ journal အကြောင်း
- `contact.html` မှာ frontend demo contact form
- Project ထဲက `images/` ပုံများကို အသုံးပြုထားသော blog နဲ့ form styling

### ဖိုင်ဖွဲ့စည်းပုံ

```text
.
├── index.html          # Personal blog home page
├── blog.css            # Blog home page အတွက် responsive CSS
├── about.html          # About page
├── contact.html        # Contact form UI
├── login.html          # Login UI
├── register.html       # Register UI
├── forgetpassword.html # Forgot-password UI
├── styles.css          # စာမျက်နှာများအတွက် CSS
└── images/             # Project ထဲတွင် အသုံးပြုထားသော ပုံများ
```

## စက်ထဲမှာ စမ်းသပ်ရန်

1. ဒီ repository ကို clone လုပ်ပါ။

   ```bash
   git clone https://github.com/USERNAME/REPOSITORY.git
   cd REPOSITORY
   ```

2. VS Code မှာ folder ကိုဖွင့်ပြီး `index.html` ကို Live Server နဲ့ဖွင့်ပါ။ ဒီဖိုင်က blog home page ဖြစ်ပါတယ်။
3. Login UI ကိုသီးခြားကြည့်ရန် `login.html` ကိုဖွင့်ပါ။ Login, register နဲ့ forgot-password စာမျက်နှာများသည် UI ဥပမာများသာဖြစ်ပြီး backend ချိတ်ဆက်ထားခြင်း မရှိပါ။
4. `about.html` နဲ့ `contact.html` ကို navigation ကနေ ကြည့်နိုင်ပါတယ်။ Contact form က demo ဖြစ်ပြီး message မပို့ပါ။

> **သတိပြုရန်:** Login, register နဲ့ forgot-password form များသည် အလုပ်လုပ်သော authentication မဟုတ်ပါ။ တကယ့် account ဖန်တီးခြင်း၊ ဝင်ရောက်ခွင့်စစ်ဆေးခြင်း သို့မဟုတ် password ပြန်လည်သတ်မှတ်ခြင်းအတွက် backend လိုအပ်ပါတယ်။

## Git နဲ့ GitHub အခြေခံ

- **Git** က ကိုယ့်စက်ထဲက project ပြောင်းလဲမှုတွေကို မှတ်တမ်းတင်ပေးတဲ့ version-control tool ဖြစ်ပါတယ်။
- **GitHub** က Git repository တွေကို online မှာသိမ်းဆည်းပြီး မျှဝေ၊ ပူးပေါင်းလုပ်ဆောင်နိုင်တဲ့ platform ဖြစ်ပါတယ်။
- **Repository** ဆိုတာ project ဖိုင်တွေနဲ့ Git မှတ်တမ်းတွေ စုထားတဲ့နေရာပါ။
- **Commit** ဆိုတာ ရွေးချယ်ထားတဲ့ ပြောင်းလဲမှုတွေကို အမည်တပ်ပြီး မှတ်တမ်းတင်တာပါ။
- **Push** က ကိုယ့်စက်ထဲက commit တွေကို GitHub သို့တင်တာဖြစ်ပြီး **Pull** က GitHub ပေါ်က ပြောင်းလဲမှုတွေကို ကိုယ့်စက်ထဲ ယူလာတာဖြစ်ပါတယ်။
- **Clone** က GitHub repository တစ်ခုလုံးကို ကိုယ့်စက်ထဲ ကူးယူတာပါ။

### Git ကို ပထမဆုံးအသုံးပြုမည့်အခါ

Terminal ကိုဖွင့်ပြီး Git ရှိမရှိ စစ်ပါ။

```bash
git --version
```

Commit မှာ ပြမည့် ကိုယ့်အမည်နဲ့ email ကို သတ်မှတ်ပါ။ ဒါတွေက Git commit ရဲ့ author အချက်အလက်များဖြစ်ပြီး website login အချက်အလက်များ မဟုတ်ပါ။

```bash
git config --global user.name "Your Name"
git config --global user.email "you@example.com"
```

### ပြောင်းလဲမှုတစ်ခုကို commit လုပ်ရန်

ဒီ project မှာ Git repository ရှိပြီးသားဖြစ်လို့ `git init` ကို ထပ်မလုပ်ပါနှင့်။ ပြောင်းလဲမှုတွေကို စစ်ဆေးပြီး README တစ်ခုတည်းကို stage လုပ်ကြည့်ပါ။

```bash
git status
git add README.md
git status
git commit -m "Add beginner README"
```

`git add` က commit ထဲထည့်မယ့် ဖိုင်ကို ရွေးပေးပြီး `git commit` က ရွေးထားတဲ့ ပြောင်းလဲမှုကို local Git မှတ်တမ်းမှာ သိမ်းပေးပါတယ်။

### GitHub မှာ repository ဖန်တီးပြီး ချိတ်ဆက်ခြင်း

1. GitHub မှာ repository အသစ်တစ်ခုဖန်တီးပါ။ ဒီ project ကို push လုပ်မယ်ဆိုရင် repository ကို README မပါဘဲ ဖန်တီးတာက စတင်သူအတွက် ပိုလွယ်ပါတယ်။
2. လက်ရှိ project က ဘယ် remote repository နဲ့ ချိတ်ထားသလဲ စစ်ပါ။

   ```bash
   git remote -v
   ```

3. Remote မရှိသေးပါက GitHub ကပေးတဲ့ HTTPS URL ကို အသုံးပြုပြီး ချိတ်ပါ။

   ```bash
   git remote add origin https://github.com/USERNAME/REPOSITORY.git
   ```

4. လက်ရှိ branch အမည်ကို စစ်ပါ။

   ```bash
   git branch --show-current
   ```

   Branch က `main` ဖြစ်ပါက ပထမဆုံး push လုပ်ရာမှာ:

   ```bash
   git push -u origin main
   ```

   Branch အမည်က တခြားတစ်ခုဖြစ်ပါက `main` အစား အဲဒီအမည်ကို အသုံးပြုပါ။ နောက်တစ်ကြိမ်တွေမှာ commit ပြီးနောက် `git push` နဲ့တင်နိုင်ပါတယ်။

### နေ့စဉ်အသုံးများသော command များ

```bash
git status                  # ပြောင်းလဲမှုအခြေအနေကို ကြည့်ရန်
git add FILE                # သီးခြားဖိုင်ကို stage လုပ်ရန်
git commit -m "Message"     # ပြောင်းလဲမှုကို မှတ်တမ်းတင်ရန်
git pull                    # GitHub မှ ပြောင်းလဲမှုများ ယူရန်
git push                    # ကိုယ့် commit များကို GitHub သို့တင်ရန်
git log --oneline           # commit မှတ်တမ်းကို အတိုချုံးကြည့်ရန်
```

## နောက်ထပ်လေ့လာရန်

- [Git documentation](https://git-scm.com/doc)
- [GitHub Docs — Get started](https://docs.github.com/en/get-started)
