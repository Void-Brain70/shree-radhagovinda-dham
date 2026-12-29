<script setup>
const exploreLinks = [
  { label: 'মন্দির পরিচিতি', href: '#temple' },
  { label: 'বাংলা পঞ্জিকা', href: '#calendar' },
  { label: 'পূজা ও উৎসব', href: '#festivals' },
  { label: 'আসন্ন অনুষ্ঠান', href: '#events' },
  { label: 'গ্যালারি', href: '#gallery' },
]

const serviceLinks = [
  { label: 'অনুদান করুন', href: '#donation' },
  { label: 'আর্থিক প্রতিবেদন', href: '#reports' },
  { label: 'ধর্মীয় বাণী', href: '#teachings' },
  { label: 'বিজ্ঞপ্তি', href: '#notice' },
  { label: 'যোগাযোগ', href: '#contact' },
]
</script>

<template>
  <footer class="site-footer">
    <div class="footer-main">
      <div class="footer-intro">
        <a class="footer-brand" href="#home">
          <img class="footer-brand__logo" src="/logo.png" alt="" width="54" height="54">
          <span>
            <span class="footer-brand__bengali">শ্রী রাধাগোবিন্দ ধাম</span>
            <span class="footer-brand__english">SHREE RADHAGOVINDA DHAM</span>
          </span>
        </a>
        <p class="footer-intro__mantra">॥ जय श्री राधे कृष्ण ॥</p>
        <p class="footer-intro__description">
          পরমেশ্বর শ্রী রাধাগোবিন্দের চরণে নিবেদিত এক পবিত্র আধ্যাত্মিক স্থান।
          ভক্তি, প্রেম ও সম্প্রীতির বন্ধনে একত্রিত হই।
        </p>
        <a class="footer-donate" href="#donation">সেবায় অংশ নিন <span aria-hidden="true">→</span></a>
      </div>

      <nav class="footer-column" aria-label="মন্দির সম্পর্কে">
        <h2 class="footer-column__heading">মন্দির</h2>
        <a v-for="link in exploreLinks" :key="link.href" :href="link.href">{{ link.label }}</a>
      </nav>

      <nav class="footer-column" aria-label="সেবা ও তথ্য">
        <h2 class="footer-column__heading">সেবা ও তথ্য</h2>
        <a v-for="link in serviceLinks" :key="link.href" :href="link.href">{{ link.label }}</a>
      </nav>

      <div class="footer-column footer-blessing">
        <h2 class="footer-column__heading">ভক্তির বন্ধনে, সেবার অঙ্গনে</h2>
        <p>
          নিত্য পূজা, ধর্মীয় উৎসব ও মানবসেবার মাধ্যমে ভক্তি এবং সম্প্রীতির চর্চায়
          আপনিও আমাদের সঙ্গে যুক্ত হোন।
        </p>
        <span class="footer-blessing__ornament" aria-hidden="true">✦ &nbsp; ✧ &nbsp; ✦</span>
      </div>
    </div>

    <div class="footer-bottom">
      <p>© {{ new Date().getFullYear() }} শ্রী রাধাগোবিন্দ ধাম। সর্বস্বত্ব সংরক্ষিত।</p>
      <a href="#home">ভক্তি <span aria-hidden="true">•</span> প্রেম <span aria-hidden="true">•</span> সেবা</a>
    </div>
  </footer>
</template>

<style scoped>
.site-footer {
  color: #e8e4da;
  background: #0b1423;
}

.footer-main {
  display: grid;
  width: min(calc(100% - 48px), 1280px);
  grid-template-columns: minmax(220px, 1.4fr) repeat(2, minmax(140px, 0.8fr)) minmax(200px, 1.1fr);
  gap: clamp(20px, 3vw, 44px);
  margin: 0 auto;
  padding: 54px 0 46px;
}

.footer-brand {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}

.footer-brand__logo {
  display: block;
  width: 54px;
  height: 54px;
  flex: 0 0 auto;
  object-fit: cover;
  border: 1px solid rgb(224 190 108 / 58%);
  border-radius: 12px;
  box-shadow: 0 4px 16px rgb(3 8 18 / 25%);
}

.footer-brand__bengali,
.footer-brand__english {
  display: block;
}

.footer-brand__bengali {
  color: #fffaf0;
  font-family: "Noto Serif Bengali", "Hind Siliguri", serif;
  font-size: 1.15rem;
  font-weight: 600;
}

.footer-brand__english {
  margin-top: 3px;
  color: #d7bd7d;
  font-family: Cinzel, Georgia, serif;
  font-size: 0.57rem;
  letter-spacing: 0.12em;
}

.footer-intro__mantra {
  margin: 20px 0 8px;
  color: #e4c474;
  font-family: "Noto Serif Devanagari", serif;
  font-size: 0.88rem;
}

.footer-intro__description,
.footer-blessing p {
  max-width: 340px;
  margin: 0;
  color: #bdbfbe;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.98rem;
  line-height: 1.8;
}

.footer-donate {
  display: inline-flex;
  align-items: center;
  gap: 12px;
  margin-top: 20px;
  color: #e4c474;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.96rem;
  text-decoration: none;
}

.footer-donate span {
  transition: transform 160ms ease;
}

.footer-donate:hover span {
  transform: translateX(4px);
}

.footer-column {
  display: flex;
  align-items: flex-start;
  flex-direction: column;
  gap: 11px;
}

.footer-column__heading {
  margin: 2px 0 7px;
  color: #f1d58f;
  font-family: "Noto Serif Bengali", "Hind Siliguri", serif;
  font-size: 1.02rem;
  font-weight: 600;
}

.footer-column > a {
  color: #c6c8c8;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.95rem;
  text-decoration: none;
  transition: color 160ms ease, transform 160ms ease;
}

.footer-column > a:hover,
.footer-column > a:focus-visible {
  color: #f1d58f;
  transform: translateX(3px);
}

.footer-blessing__ornament {
  margin-top: 8px;
  color: #c9a84e;
  font-size: 0.8rem;
  letter-spacing: 0.08em;
}

.footer-bottom {
  display: flex;
  width: min(calc(100% - 48px), 1280px);
  min-height: 64px;
  align-items: center;
  justify-content: space-between;
  gap: 16px;
  margin: 0 auto;
  border-top: 1px solid rgb(255 255 255 / 11%);
  color: #a9adad;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.88rem;
}

.footer-bottom p {
  margin: 0;
}

.footer-bottom a {
  color: #d5bd80;
  text-decoration: none;
}

.footer-bottom a span {
  padding: 0 4px;
  color: #9e8550;
}

@media (max-width: 900px) {
  .footer-main {
    grid-template-columns: repeat(2, minmax(0, 1fr));
    gap: 30px 24px;
    padding: 44px 0 38px;
  }
}

@media (max-width: 560px) {
  .footer-main,
  .footer-bottom {
    width: calc(100% - 32px);
  }

  .footer-main {
    grid-template-columns: 1fr 1fr;
    gap: 24px 16px;
  }

  .footer-intro,
  .footer-blessing {
    grid-column: 1 / -1;
  }

  .footer-bottom {
    min-height: 74px;
    align-items: flex-start;
    flex-direction: column;
    justify-content: center;
    gap: 4px;
    padding: 12px 0;
    font-size: 0.82rem;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    transition-duration: 0.01ms !important;
  }
}
</style>
