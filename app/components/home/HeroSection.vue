<template>
  <section
    id="home"
    class="relative flex min-h-[min(740px,calc(100svh-116px))] items-center overflow-hidden bg-[#101a2d] bg-[radial-gradient(ellipse_at_75%_48%,rgb(44_62_96_/_54%),transparent_36%),radial-gradient(ellipse_at_12%_100%,rgb(26_45_74_/_58%),transparent_45%)] text-[#f8f4e9] max-[760px]:min-h-0"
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
      class="relative z-10 mx-auto grid w-[min(calc(100%-4rem),1280px)] grid-cols-[minmax(0,1.05fr)_minmax(300px,0.95fr)] items-center gap-[clamp(2rem,6vw,5.25rem)] py-[clamp(3rem,6vw,4.75rem)] max-[760px]:w-[min(calc(100%-2.5rem),600px)] max-[760px]:grid-cols-1 max-[760px]:gap-8 max-[760px]:py-11 max-[420px]:w-[calc(100%-2.25rem)] max-[420px]:gap-[26px] max-[420px]:py-[38px]"
    >
      <div class="mx-auto w-full max-w-[620px] max-[760px]:text-center">
        <p class="mb-[26px] font-['Noto_Serif_Devanagari',serif] text-[1.05rem] tracking-[0.04em] text-[#e7c878] max-[760px]:mb-5">
          ॥ जय श्री राधे कृष्ण ॥
        </p>
        <p class="mb-4 flex items-center gap-3 font-sans text-base tracking-[0.06em] text-[#e4c474] max-[760px]:justify-center">
          <span class="h-px w-7 bg-[#c9a84e]" aria-hidden="true"></span>
          শ্রী রাধাগোবিন্দ ধাম
          <span class="h-px w-7 bg-[#c9a84e]" aria-hidden="true"></span>
        </p>
        <h1
          id="hero-title"
          class="text-[clamp(2.8rem,6vw,5.25rem)] font-semibold leading-[1.22] tracking-[-0.035em] text-[#fffaf0] max-[420px]:text-[clamp(2.45rem,12vw,3.1rem)]"
        >
          ভক্তির বন্ধনে,<br>
          <em class="not-italic text-[#e6c46e]">সেবার অঙ্গনে।</em>
        </h1>
        <p class="mx-0 mt-6 max-w-[570px] font-sans text-[clamp(1rem,1.7vw,1.22rem)] leading-[1.9] text-[#d3d4d1] max-[760px]:mx-auto">
          পরমেশ্বর শ্রী রাধাগোবিন্দের চরণে নিবেদিত এক পবিত্র আধ্যাত্মিক স্থান।
          আসুন, ভক্তি, প্রেম ও সম্প্রীতির বন্ধনে একত্রিত হই।
        </p>
        <a
          class="mt-[30px] inline-flex min-h-[52px] items-center gap-6 rounded-[3px] border border-[#e1c16d] bg-[#e1c16d] px-[22px] font-sans text-base font-semibold text-[#151c2a] transition-colors hover:bg-transparent hover:text-[#f8f4e9] focus-visible:bg-transparent focus-visible:text-[#f8f4e9]"
          href="#temple"
        >
          মন্দির পরিচিতি
          <span class="font-sans text-xl" aria-hidden="true">→</span>
        </a>
        <div
          class="mt-[26px] flex items-center gap-[14px] font-sans text-[0.95rem] text-[#c8c8c2] max-[760px]:justify-center"
          aria-label="আমাদের মূলমন্ত্র"
        >
          <span>ভক্তি</span>
          <i class="size-1 rounded-full bg-[#d6b45e]" aria-hidden="true"></i>
          <span>প্রেম</span>
          <i class="size-1 rounded-full bg-[#d6b45e]" aria-hidden="true"></i>
          <span>সম্প্রীতি</span>
        </div>
      </div>

      <div class="relative mx-auto grid w-full max-w-[440px] place-items-center max-[760px]:w-[min(68vw,340px)]">
        <div
          class="absolute aspect-square w-[108%] rounded-full border border-[#e7c46f]/25 shadow-[0_0_0_16px_rgb(231_196_111_/_3%),0_0_90px_rgb(231_196_111_/_12%)]"
          aria-hidden="true"
        ></div>
        <figure
          class="relative m-0 aspect-square w-full rounded-full border border-[#e7c46f]/60 bg-[#111a2b] p-[10px] shadow-[0_24px_70px_rgb(0_0_0_/_34%)] before:pointer-events-none before:absolute before:inset-[5px] before:z-[1] before:rounded-full before:border before:border-[#e7c46f]/25 before:content-['']"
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

    <a
      class="absolute bottom-6 left-1/2 grid h-[42px] w-[26px] -translate-x-1/2 place-items-start justify-center rounded-full border border-[#e2be68]/50 pt-2 max-[760px]:hidden"
      href="#temple"
      aria-label="মন্দির পরিচিতি অংশে যান"
    >
      <span class="h-[7px] w-[3px] animate-bounce rounded-sm bg-[#e4c474] motion-reduce:animate-none"></span>
    </a>
  </section>
</template>
