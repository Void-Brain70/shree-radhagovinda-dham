<template>
  <section id="temple" class="temple" aria-labelledby="temple-title">
    <div class="temple__inner">
      <div class="temple__heading">
        <p class="temple__eyebrow"><span aria-hidden="true">✦</span> আমাদের পবিত্র ঠিকানা</p>
        <h2 id="temple-title">আমাদের মন্দির</h2>
        <p class="temple__subtitle">ভক্তি ও আধ্যাত্মিকতার পবিত্র ঠিকানা</p>
        <span class="temple__divider" aria-hidden="true"><i></i>❖<i></i></span>
      </div>

      <p class="temple__description">
        শ্রী রাধাগোবিন্দ ধাম একটি পবিত্র ধর্মীয় ও আধ্যাত্মিক কেন্দ্র, যেখানে শ্রী রাধা ও
        গোবিন্দের আরাধনা, নিত্য পূজা, ধর্মীয় অনুষ্ঠান এবং মানবসেবার মাধ্যমে ভক্তি ও
        সম্প্রীতির চর্চা করা হয়।
      </p>

      <div class="temple__pillars">
        <article class="pillar">
          <span class="pillar__number">০১</span>
          <h3>নিত্য পূজা</h3>
          <p>শ্রী রাধাগোবিন্দের চরণে প্রতিদিনের আরাধনা ও ভক্তি নিবেদন।</p>
        </article>
        <article class="pillar">
          <span class="pillar__number">০২</span>
          <h3>ধর্মীয় উৎসব</h3>
          <p>পূজা, কীর্তন ও সাংস্কৃতিক আয়োজনে ভক্তি ও আনন্দের মিলন।</p>
        </article>
        <article class="pillar">
          <span class="pillar__number">০৩</span>
          <h3>মানবসেবা</h3>
          <p>সেবা ও সম্প্রীতির মধ্য দিয়ে সকলের পাশে থাকার প্রয়াস।</p>
        </article>
      </div>
    </div>
  </section>
</template>

<style scoped>
.temple {
  position: relative;
  overflow: hidden;
  padding: clamp(60px, 7vw, 92px) 24px;
  color: #172238;
  background:
    radial-gradient(ellipse at 50% 0%, rgb(228 205 151 / 20%), transparent 42%),
    #f7f3e9;
}

.temple::before,
.temple::after {
  position: absolute;
  width: 300px;
  height: 300px;
  border: 1px solid rgb(172 137 64 / 12%);
  border-radius: 50%;
  content: "";
  pointer-events: none;
}

.temple::before {
  top: -220px;
  left: -130px;
}

.temple::after {
  right: -180px;
  bottom: -230px;
  width: 390px;
  height: 390px;
}

.temple__inner {
  position: relative;
  z-index: 1;
  width: min(100%, 1120px);
  margin: 0 auto;
}

.temple__heading {
  text-align: center;
}

.temple__eyebrow {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 9px;
  margin: 0 0 12px;
  color: #9c7935;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.98rem;
}

.temple__eyebrow span {
  font-size: 0.75rem;
}

.temple h2 {
  margin: 0;
  color: #14213a;
  font-family: "Noto Serif Bengali", "Hind Siliguri", serif;
  font-size: clamp(2.3rem, 4vw, 3.5rem);
  font-weight: 600;
  line-height: 1.35;
}

.temple__subtitle {
  margin: 5px 0 0;
  color: #7e7461;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 1.14rem;
}

.temple__divider {
  display: flex;
  align-items: center;
  justify-content: center;
  gap: 12px;
  margin-top: 23px;
  color: #b18b3f;
  font-size: 0.9rem;
}

.temple__divider i {
  width: 42px;
  height: 1px;
  background: #cdbb92;
}

.temple__description {
  max-width: 850px;
  margin: 22px auto 0;
  color: #555b62;
  font-family: "Hind Siliguri", sans-serif;
  font-size: clamp(1.05rem, 1.7vw, 1.2rem);
  line-height: 1.95;
  text-align: center;
}

.temple__pillars {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
  gap: 16px;
  margin-top: 38px;
}

.pillar {
  position: relative;
  min-height: 194px;
  padding: 28px 28px 25px;
  border: 1px solid #e8dfcc;
  background: rgb(255 255 255 / 62%);
  box-shadow: 0 14px 40px rgb(27 37 52 / 5%);
  transition: border-color 180ms ease, transform 180ms ease, box-shadow 180ms ease;
}

.pillar:hover {
  transform: translateY(-4px);
  border-color: #d2b776;
  box-shadow: 0 18px 42px rgb(27 37 52 / 9%);
}

.pillar__number {
  color: #ae8b47;
  font-family: Cinzel, Georgia, serif;
  font-size: 0.76rem;
  letter-spacing: 0.1em;
}

.pillar h3 {
  margin: 13px 0 8px;
  color: #19253a;
  font-family: "Noto Serif Bengali", "Hind Siliguri", serif;
  font-size: 1.35rem;
  font-weight: 600;
}

.pillar p {
  margin: 0;
  color: #656a6d;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.98rem;
  line-height: 1.75;
}

@media (max-width: 700px) {
  .temple__pillars {
    grid-template-columns: 1fr;
    gap: 12px;
    margin-top: 28px;
  }

  .pillar {
    min-height: auto;
    padding: 23px;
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
