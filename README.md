# জাহিদ হাসান মিলু — ব্যক্তিগত ওয়েবসাইট

পুরো ওয়েবসাইটটি একটিমাত্র ফাইলে: `index.html`। কোনো বিল্ড বা ইনস্টল লাগে না।

## লিংক ও তথ্য বদলানো
`index.html` ফাইলটি যেকোনো টেক্সট এডিটরে (VS Code, Notepad) খুলুন।
- **যোগাযোগের লিংক:** ফাইলের একদম নিচে `const LINKS = { ... }` অংশে ইউটিউব, ফেসবুক, হোয়াটসঅ্যাপ, ইমেইল বসান। খালি রাখলে সেই বাটন দেখাবে না।
- **লেখা:** প্রতিটি লেখা দুবার আছে — `lang="bn"` (বাংলা) আর `lang="en"` (ইংরেজি)। দুটোই বদলাবেন।

## Vercel-এ পাবলিশ (সবচেয়ে সহজ)
1. https://vercel.com এ GitHub দিয়ে লগইন করুন।
2. **Add New → Project**। GitHub রিপো থাকলে সেটা বেছে নিন; না থাকলে নিচের GitHub ধাপ আগে করুন।
3. Framework Preset: **Other**। কিছু না বদলে **Deploy** চাপুন।
4. কয়েক সেকেন্ডে একটা লিংক পাবেন (যেমন `jahidhasanmilu.vercel.app`)। Settings → Domains থেকে নিজের ডোমেইনও যুক্ত করা যায়।

## GitHub Pages-এ পাবলিশ
1. GitHub-এ নতুন repository বানান (যেমন `milu`), Public রাখুন।
2. **Add file → Upload files** দিয়ে এই ফোল্ডারের সব ফাইল আপলোড করে Commit করুন।
3. Settings → Pages → Source: `main` branch, `/ (root)` → Save।
4. এক-দুই মিনিটে লিংক পাবেন: `https://আপনার-ইউজারনেম.github.io/milu/`

## Netlify (ড্র্যাগ-অ্যান্ড-ড্রপ)
https://app.netlify.com/drop এ এই ফোল্ডারটা টেনে ছেড়ে দিলেই পাবলিশ।
