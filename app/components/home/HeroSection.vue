<script setup>
// TODO: replace with the temple's real values before publishing
const heroInfo = [
  { label: 'নিত্য দর্শন', value: 'সকাল ৬টা – রাত ৯টা' },
  { label: 'পরবর্তী উৎসব', value: 'জন্মাষ্টমী' },
]
</script>

<template>
  <section
    id="home"
    class="relative flex min-h-0 items-center overflow-hidden bg-[#101a2d] bg-[radial-gradient(ellipse_at_75%_48%,rgb(44_62_96/54%),transparent_36%),radial-gradient(ellipse_at_12%_100%,rgb(26_45_74/58%),transparent_45%)] font-['Hind_Siliguri',sans-serif] text-[#f8f4e9] min-[760px]:min-h-[min(700px,calc(100svh-116px))]"
    aria-labelledby="hero-title"
  >
    <span
      class="pointer-events-none absolute -left-[180px] -top-[250px] size-[370px] rounded-full border border-[#dcb861]/10"
      aria-hidden="true"
    ></span>
    <span
      class="pointer-events-none absolute -bottom-[270px] -right-[270px] size-[570px] rounded-full border border-[#dcb861]/10"
      aria-hidden="true"
    ></span>

    <div
      class="relative z-10 mx-auto grid w-[calc(100%-28px)] grid-cols-1 items-center gap-6 py-8 min-[420px]:w-[calc(100%-36px)] min-[760px]:w-[min(calc(100%-48px),1360px)] min-[760px]:grid-cols-[minmax(0,1fr)_minmax(260px,0.85fr)] min-[760px]:gap-[clamp(2rem,4vw,3.75rem)] min-[760px]:py-[clamp(2.25rem,4.5vw,3.5rem)]"
    >
      <div class="mx-auto w-full max-w-[600px] text-center min-[760px]:mx-0 min-[760px]:text-left">
        <p class="mb-2.5 font-['Noto_Serif_Devanagari',serif] text-[1.02rem] tracking-[0.04em] text-[#e7c878]">
          ॥ जय श्री राधे कृष्ण ॥
        </p>
        <p class="mb-2.5 flex items-center justify-center gap-3 text-[0.95rem] tracking-[0.06em] text-[#e4c474] min-[760px]:justify-start">
          <span class="h-px w-7 bg-[#c9a84e]" aria-hidden="true"></span>
          শ্রীশ্রী রাধা-গোবিন্দ হরিসভা
          <span class="h-px w-7 bg-[#c9a84e] min-[760px]:hidden" aria-hidden="true"></span>
        </p>
        <h1
          id="hero-title"
          class="font-['Noto_Serif_Bengali','Hind_Siliguri',serif] text-[clamp(2.3rem,11vw,3rem)] font-semibold leading-[1.2] tracking-[-0.02em] text-[#fffaf0] min-[760px]:text-[clamp(2.7rem,5vw,4.75rem)]"
        >
          ভক্তির বন্ধনে,<br>
          <em class="not-italic text-[#e6c46e]">সেবার অঙ্গনে।</em>
        </h1>
        <p class="mx-auto mt-4 max-w-[540px] text-[clamp(1rem,1.5vw,1.15rem)] leading-[1.8] text-[#d3d4d1] min-[760px]:mx-0">
          শ্রী রাধাগোবিন্দের চরণে নিবেদিত এই পবিত্র অঙ্গনে আপনাকে স্বাগতম।
          নিত্য পূজা, ভজন-কীর্তন ও মানবসেবায় গড়ে উঠেছে ভক্তির এক ঘর।
        </p>
        <a
          class="mt-6 inline-flex min-h-[50px] items-center gap-3 rounded-[3px] border border-[#e1c16d] bg-[#e1c16d] px-[22px] text-base font-semibold text-[#151c2a] transition-colors duration-150 hover:bg-transparent hover:text-[#f8f4e9] focus-visible:bg-transparent focus-visible:text-[#f8f4e9] motion-reduce:transition-none"
          href="#temple"
        >
          মন্দির পরিচিতি
          <span class="text-xl leading-none" aria-hidden="true">→</span>
        </a>

        <dl class="mx-auto mt-6 grid max-w-[540px] grid-cols-1 gap-3 border-t border-white/10 pt-5 text-left min-[480px]:grid-cols-2 min-[760px]:mx-0">
          <div v-for="info in heroInfo" :key="info.label">
            <dt class="text-[0.78rem] tracking-[0.06em] text-[#c9a84e]">{{ info.label }}</dt>
            <dd class="mt-0.5 text-[0.95rem] text-[#f8f4e9]">{{ info.value }}</dd>
          </div>
        </dl>

        <div
          class="mt-5 flex items-center justify-center gap-[14px] text-[0.92rem] text-[#c8c8c2] min-[760px]:justify-start"
          aria-label="আমাদের মূলমন্ত্র"
        >
          <span>ভক্তি</span>
          <i class="size-1 rounded-full bg-[#d6b45e]" aria-hidden="true"></i>
          <span>প্রেম</span>
          <i class="size-1 rounded-full bg-[#d6b45e]" aria-hidden="true"></i>
          <span>সম্প্রীতি</span>
        </div>
      </div>

      <div class="relative mx-auto grid w-[min(62vw,320px)] place-items-center min-[760px]:w-full min-[760px]:max-w-[420px]">
        <div
          class="absolute aspect-square w-[108%] rounded-full border border-[#e7c46f]/25 shadow-[0_0_0_16px_rgb(231_196_111/3%),0_0_90px_rgb(231_196_111/12%)]"
          aria-hidden="true"
        ></div>
        <figure
          class="relative m-0 aspect-square w-full rounded-full border border-[#e7c46f]/60 bg-[#111a2b] p-[10px] shadow-[0_24px_70px_rgb(0_0_0/34%)] before:pointer-events-none before:absolute before:inset-[5px] before:z-[1] before:rounded-full before:border before:border-[#e7c46f]/25 before:content-['']"
        >
          <img
            class="block size-full rounded-full object-cover"
            src="/logo.png"
            alt="শ্রীকৃষ্ণ ও শ্রীরাধার সোনালি শিল্পচিত্র"
            width="800"
            height="800"
            fetchpriority="high"
          >
          <figcaption class="absolute inset-x-0 bottom-5 z-[2] mx-auto w-fit whitespace-nowrap rounded-full border border-[#e7c46f]/60 bg-[#0a1221]/90 px-[17px] py-[7px] font-['Noto_Serif_Bengali',serif] text-sm text-[#f7e5b3]">
            শ্রী শ্রী রাধাগোবিন্দ
          </figcaption>
        </figure>
        <span class="absolute right-[7%] top-[8%] text-[1.7rem] text-[#f0d383]" aria-hidden="true">✦</span>
        <span class="absolute bottom-[8%] left-[3%] text-[1.4rem] text-[#f0d383]" aria-hidden="true">✧</span>
      </div>
    </div>
  </section>
</template>
