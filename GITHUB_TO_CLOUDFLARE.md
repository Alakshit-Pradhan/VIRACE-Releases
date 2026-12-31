# GitHub se Cloudflare: map packs ki poori guide

Yeh guide batati hai ki VIRACE ke map (Mumbai, Switzerland aur baaki packs) pehle GitHub par kaise rakhe jaate hain, aur baad mein Cloudflare par kaise le jaate hain. Har kadam likha hai. Pehle poora padhiye, phir kaam shuru kijiye.

## 1. Pehle samajhiye

- **Pack** = ek map ki taiyaar file. Isme sirf game ka data hota hai, code nahi.
- **packs.json** = packs ki list. Game sabse pehle yahi padhta hai: kaun sa pack hai, kitna bada hai, aur sahi hai ya nahi.
- **GitHub Releases** = abhi packs yahin rahenge. Free hai.
- **Cloudflare R2** = Cloudflare ka godown. Download ka paisa nahi lagta. Bahut zyada players ke liye bana hai.

Player ko kuch nahi karna padta. Woh game mein map chunta hai, game khud download karta hai, jaanchta hai aur laga deta hai.

| | GitHub Releases | Cloudflare R2 |
|---|---|---|
| Kharcha | Free | 10 GB tak free, uske baad lagbhag 0.015 dollar har GB, har mahine |
| Card chahiye? | Nahi | Haan |
| Apna domain chahiye? | Nahi | Haan |
| Ek file | 2 GB se chhoti | Badi bhi chalegi |
| Download ka kharcha | Kuch nahi | Kuch nahi |
| Bahut zyada download par | GitHub speed kam kar sakta hai ya account rok sakta hai | Dikkat nahi |

## 2. Kab badalna hai

GitHub par hi rahiye jab tak sab theek chal raha hai. Cloudflare par tab jaaiye jab inme se koi baat ho:

- Har mahine hazaaron log map download kar rahe hain.
- Players bolein ki download bahut dheema hai ya ruk jaata hai.
- GitHub ki taraf se zyada istemaal ka email aaye.

Pehle se badalne ka koi fayda nahi, kyunki Cloudflare ke liye card aur domain chahiye.

## 3. GitHub par pack kaise daalein

1. Game ka build ban jaane ke baad packs ka folder banaiye. Yeh command kuch upload nahi karti:

```
python Tools/package_web_packs.py
```

2. Command ke aakhir mein teen `gh` commands chhapti hain. Unhe usi order mein chalaiye:
   - pehli nayi release banati hai
   - doosri map ki files daalti hai
   - teesri `packs.json` daalti hai
3. **packs.json hamesha sabse aakhir mein.** Warna game ko list mil jaayegi par files nahi milengi.
4. Browser mein VIRACE-Releases kholiye, Releases par jaaiye, aur dekhiye ki saari files aa gayi.
5. Phone par game kholiye, ek chhota pack download kijiye, aur map chalakar dekhiye.

**Dhyan rahe:** pack sirf usi build ke game ke saath chalta hai. Naya build banega to `Config/DefaultGame.ini` mein `ContentVersion` ek badhana hai aur naya `Tag` dena hai, jaise `packs-v2`.

## 4. Cloudflare ki taiyaari (ek hi baar)

Yeh kaam aapko khud karna hai, kyunki isme password aur card lagta hai. Password ya card number kisi ko chat mein mat bhejiye.

1. dash.cloudflare.com par account banaiye aur email verify kijiye.
2. Do kadam wali suraksha (2FA) chalu kijiye.
3. Ek domain lijiye, jaise `aapkanaam.com`. Cloudflare se le sakte hain. Kahin aur se liya ho to use Cloudflare account mein jodiye.
4. Left menu mein **R2** kholiye aur use chalu kijiye. Yahan card maanga jaata hai.
5. Billing mein **budget alert** lagaiye, jaise 5 dollar. Kharcha badhe to email aayega.
6. R2 mein **Create bucket** dabaiye. Naam: `virace-packs`.
7. Bucket ki **Settings** mein **Custom Domains** par jaaiye aur `packs.aapkanaam.com` jodiye. Status Active hone tak rukiye.

**r2.dev wala pata mat istemaal kijiye.** Cloudflare khud kehta hai ki woh sirf test ke liye hai, aur zyada download par use dheema kar deta hai.

## 5. Files Cloudflare par daalna

Badi files ke liye **rclone** naam ka free program theek rehta hai. Beech mein net jaaye to dobara chala sakte hain.

1. rclone.org se rclone lijiye.
2. Cloudflare mein R2 kholiye, phir **Manage API Tokens**. Ek token banaiye: sirf Object Read and Write, sirf `virace-packs` bucket ke liye.
3. Token ki dono chaabi ek hi baar dikhti hain. Unhe password manager mein rakhiye. Kisi ko mat dikhaiye, aur GitHub par kabhi mat daaliye.
4. `rclone config` chalaiye aur naya remote banaiye:
   - naam: `r2`
   - type: `s3`
   - provider: `Cloudflare`
   - dono chaabi aur endpoint: jo Cloudflare ne dikhaya
5. Files bhejiye. Folder ka naam wahi ho jo game ka `Tag` hai:

```
rclone copy "PACKS_KA_FOLDER" r2:virace-packs/packs-v1 --exclude packs.json --progress
rclone copy "PACKS_KA_FOLDER/packs.json" r2:virace-packs/packs-v1 --progress
```

6. Files sahi pahunchi ya nahi:

```
rclone check "PACKS_KA_FOLDER" r2:virace-packs/packs-v1
```

7. Browser mein yeh pata kholiye. List dikhni chahiye:

```
https://packs.aapkanaam.com/packs-v1/packs.json
```

## 6. Game ko naya pata batana

`Config/DefaultGame.ini` mein `[Virace.WebPacks]` ke neeche do line badalni hain:

```
BaseUrl=https://packs.aapkanaam.com
OwnHost=packs.aapkanaam.com
```

- `BaseUrl` = files kahan hain. Aakhir mein `/` nahi lagana.
- `OwnHost` = suraksha. Game sirf GitHub aur is ek pate se download karega, kisi aur se nahi.
- Naye build ke packs hain to `Tag` aur `ContentVersion` bhi badhaiye.

Phir naya build banaiye aur update daaliye.

## 7. Purane players ka kya hoga

Jinke phone mein purana game hai, unka game abhi bhi GitHub se hi download karega. Isliye:

- GitHub wali purani release **turant delete mat kijiye**.
- Kam se kam 2 se 3 mahine rehne dijiye, jab tak zyadatar log update na kar lein.
- Jo map pehle se download hai, woh chalta rahega.

## 8. Chalu karne se pehle ki jaanch

- [ ] `packs.json` browser mein khulti hai
- [ ] `rclone check` mein koi galti nahi
- [ ] Phone par ek chhota pack download hua aur chala
- [ ] Download beech mein roka aur dobara chalu kiya, wahin se aage badha
- [ ] Mobile data par bhi chala
- [ ] Budget alert laga hua hai
- [ ] GitHub wali purani release abhi bhi maujood hai

## 9. Kuch galat ho to

| Dikkat | Kya karein |
|---|---|
| Game mein map ki list nahi aati | `BaseUrl`, `OwnHost` aur `Tag` ek-ek akshar milaiye |
| Browser mein 404 | Folder ka naam `Tag` se alag hai, ya file nahi pahunchi |
| Error 429 | Aap r2.dev wala pata istemaal kar rahe hain. Apna domain lagaiye |
| Download ke baad galti | File adhoori hai. `rclone copy` dobara chalaiye |
| Pack purane game mein nahi chalta | Pack doosre build ka hai. `Tag` aur `ContentVersion` dekhiye |
| Sab kuch bigad gaya | `BaseUrl` mein GitHub ka pata wapas daaliye aur naya build dijiye |

GitHub ka pata, wapas jaane ke liye:

```
https://github.com/Alakshit-Pradhan/VIRACE-Releases/releases/download
```

## 10. Kabhi mat bhooliye

- Source code, asli project files aur chaabiyan (keys) kabhi public jagah mat daaliye. Sirf taiyaar packs.
- Files pehle, `packs.json` aakhir mein.
- Purani jagah tabhi band kijiye jab nayi jagah phone par chal jaaye.
- Google Play par daalne se pehle Google ka niyam padhna hai: bahar se code download karna mana hai. Itne bade data packs bahar se dena chalega ya nahi, yeh tab pakka karna hai. Zaroorat padi to Google ka apna pack system use hoga.

Daam aur niyam badal sakte hain. Shuru karne se pehle Cloudflare ka R2 pricing page aur GitHub ka About releases page ek baar dekh lijiye.
