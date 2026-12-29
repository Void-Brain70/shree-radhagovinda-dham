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
  { label: 'ধর্মীয় বাণী', href: '#teachings' },
  { label: 'বিজ্ঞপ্তি', href: '#notice' },
  { label: 'যোগাযোগ', href: '#contact' },
]
</script>

<template>
  <footer class="bg-[#0b1423] font-['Hind_Siliguri',sans-serif] text-[#e8e4da]">
    <div class="mx-auto grid w-[calc(100%-32px)] grid-cols-2 gap-x-4 gap-y-6 pb-8 pt-9 min-[560px]:w-[min(calc(100%-48px),1360px)] min-[560px]:gap-x-6 min-[560px]:gap-y-6 min-[900px]:grid-cols-[minmax(220px,1.4fr)_repeat(2,minmax(140px,0.8fr))_minmax(200px,1.1fr)] min-[900px]:gap-[clamp(20px,3vw,44px)] min-[900px]:pb-9 min-[900px]:pt-11">
      <div class="col-span-full min-[560px]:col-span-1">
        <a class="inline-flex items-center gap-3 text-inherit no-underline" href="#home">
          <img
            class="size-13.5 shrink-0 rounded-xl border border-[#e0be6c]/58 object-cover shadow-[0_4px_16px_rgb(3_8_18/25%)]"
            src="/logo.png"
            alt=""
            width="800"
            height="800"
          >
          <span>
            <span class="block font-['Noto_Serif_Bengali','Hind_Siliguri',serif] text-[1.15rem] font-semibold text-[#fffaf0]">শ্রীশ্রী রাধা-গোবিন্দ হরিসভা</span>
            <span class="mt-0.75 block font-[Cinzel,Georgia,serif] text-[0.57rem] tracking-[0.12em] text-[#d7bd7d]">SREE SREE RADHA GOVINDO HORISOVA</span>
          </span>
        </a>
        <p class="mb-1.5 mt-4 font-['Noto_Serif_Devanagari',serif] text-[0.88rem] text-[#e4c474]">॥ जय श्री राधे कृष्ण ॥</p>
        <p class="max-w-85 text-[0.96rem] leading-[1.75] text-[#bdbfbe]">
          পরমেশ্বর শ্রী রাধাগোবিন্দের চরণে নিবেদিত এক পবিত্র আধ্যাত্মিক স্থান।
          ভক্তি, প্রেম ও সম্প্রীতির বন্ধনে একত্রিত হই।
        </p>
        <a
          class="group mt-4 inline-flex items-center gap-3 text-[0.96rem] text-[#e4c474] no-underline"
          href="#donation"
        >
          সেবায় অংশ নিন
          <span class="transition-transform duration-150 group-hover:translate-x-1 motion-reduce:transition-none" aria-hidden="true">→</span>
        </a>
      </div>

      <nav class="flex flex-col items-start gap-2.5" aria-label="মন্দির সম্পর্কে">
        <h2 class="mb-1.5 font-['Noto_Serif_Bengali','Hind_Siliguri',serif] text-[1.02rem] font-semibold text-[#f1d58f]">মন্দির</h2>
        <a
          v-for="link in exploreLinks"
          :key="link.href"
          class="text-[0.95rem] text-[#c6c8c8] no-underline transition-[color,transform] duration-150 hover:translate-x-0.75 hover:text-[#f1d58f] focus-visible:translate-x-0.75 focus-visible:text-[#f1d58f] motion-reduce:transition-none"
          :href="link.href"
        >{{ link.label }}</a>
      </nav>

      <nav class="flex flex-col items-start gap-2.5" aria-label="সেবা ও তথ্য">
        <h2 class="mb-1.5 font-['Noto_Serif_Bengali','Hind_Siliguri',serif] text-[1.02rem] font-semibold text-[#f1d58f]">সেবা ও তথ্য</h2>
        <a
          v-for="link in serviceLinks"
          :key="link.href"
          class="text-[0.95rem] text-[#c6c8c8] no-underline transition-[color,transform] duration-150 hover:translate-x-0.75 hover:text-[#f1d58f] focus-visible:translate-x-0.75 focus-visible:text-[#f1d58f] motion-reduce:transition-none"
          :href="link.href"
        >{{ link.label }}</a>
      </nav>

      <div class="col-span-full flex flex-col items-start gap-2.5 min-[560px]:col-span-1">
        <h2 class="mb-1.5 font-['Noto_Serif_Bengali','Hind_Siliguri',serif] text-[1.02rem] font-semibold text-[#f1d58f]">একত্রে থাকি</h2>
        <p class="max-w-85 text-[0.96rem] leading-[1.75] text-[#bdbfbe]">
          নিত্য পূজা, ধর্মীয় উৎসব ও মানবসেবায় আপনিও আমাদের সঙ্গে যুক্ত হোন।
        </p>
        <span class="mt-1 text-[0.8rem] tracking-[0.08em] text-[#c9a84e]" aria-hidden="true">✦ &nbsp; ✧ &nbsp; ✦</span>
      </div>
    </div>

    <div class="mx-auto flex min-h-16 w-[calc(100%-32px)] flex-col items-start justify-center gap-1 border-t border-white/11 py-3 text-[0.82rem] text-[#a9adad] min-[560px]:min-h-14 min-[560px]:w-[min(calc(100%-48px),1360px)] min-[560px]:flex-row min-[560px]:items-center min-[560px]:justify-between min-[560px]:gap-4 min-[560px]:py-0 min-[560px]:text-[0.88rem]">
      <p>© {{ new Date().getFullYear() }} শ্রীশ্রী রাধা-গোবিন্দ হরিসভা। সর্বস্বত্ব সংরক্ষিত।</p>
      <a class="text-[#d5bd80] no-underline" href="#home">
        ভক্তি <span class="px-1 text-[#9e8550]" aria-hidden="true">•</span> প্রেম <span class="px-1 text-[#9e8550]" aria-hidden="true">•</span> সেবা
      </a>
    </div>
  </footer>
</template>
