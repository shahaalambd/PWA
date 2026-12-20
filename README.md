# ছোটদের শেখার ঘর

## GitHub Pages-এ লাইভ করার ধাপ
1. GitHub-এ নতুন রিপো বানান (Public)।
2. Add file → Upload files দিয়ে এই ফোল্ডারের সব ফাইল (index.html, manifest.json, sw.js, icon-192.png, icon-512.png) তুলুন, Commit করুন।
3. Settings → Pages → Source: Deploy from a branch → Branch: main, folder: / (root) → Save।
4. ১-২ মিনিট পর লিংক পাবেন: https://আপনার-নাম.github.io/রিপো-নাম/
5. মোবাইল বা ট্যাবলেটের Chrome-এ লিংক খুলে মেনু থেকে Install app / Add to Home screen দিন।

## আপডেট দেওয়ার সময়
index.html বদলালে sw.js-এর প্রথম লাইনে ভার্সন নাম বদলান (যেমন v1 থেকে v2), নইলে পুরনো ভার্সন ক্যাশে থেকে যাবে।
