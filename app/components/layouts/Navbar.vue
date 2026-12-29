<script setup>
import { onBeforeUnmount, onMounted, ref } from 'vue'

const isMenuOpen = ref(false)

const navItems = [
  { label: 'হোম', href: '#home' },
  { label: 'মন্দির পরিচিতি', href: '#temple' },
  { label: 'বাংলা পঞ্জিকা', href: '#calendar' },
  { label: 'পূজা ও উৎসব', href: '#festivals' },
  { label: 'অনুদান', href: '#donation' },
  { label: 'আর্থিক প্রতিবেদন', href: '#reports' },
  { label: 'ধর্মীয় বাণী', href: '#teachings' },
  { label: 'গ্যালারি', href: '#gallery' },
  { label: 'যোগাযোগ', href: '#contact' },
]

let desktopQuery

function closeMenu() {
  isMenuOpen.value = false
}

function handleKeydown(event) {
  if (event.key === 'Escape') {
    closeMenu()
  }
}

function handleViewportChange(event) {
  if (event.matches) {
    closeMenu()
  }
}

onMounted(() => {
  desktopQuery = window.matchMedia('(min-width: 1100px)')
  desktopQuery.addEventListener('change', handleViewportChange)
  window.addEventListener('keydown', handleKeydown)
})

onBeforeUnmount(() => {
  desktopQuery?.removeEventListener('change', handleViewportChange)
  window.removeEventListener('keydown', handleKeydown)
})
</script>

<template>
  <header class="sticky top-0 z-20 bg-[#101a2d] font-['Hind_Siliguri',sans-serif] text-[#f8f4e9] shadow-[0_8px_28px_rgb(5_12_24/16%)]">
    <div class="flex flex-wrap items-baseline justify-center gap-x-3 gap-y-0.5 bg-[#0a1221] px-3 py-1.25 text-center text-[0.68rem] leading-[1.35] tracking-[0.035em] text-[#f3d992] min-[480px]:px-5 min-[480px]:text-[0.77rem]">
      <span class="font-['Noto_Serif_Devanagari','Hind_Siliguri',serif]">॥ जय श्री राधे कृष्ण ॥</span>
      <span class="font-['Hind_Siliguri',sans-serif] text-[#d7d2c5]">ভক্তির বন্ধনে, সেবার অঙ্গনে</span>
    </div>

    <div class="mx-auto flex min-h-18.5 w-[calc(100%-28px)] items-center justify-between gap-3.5 min-[480px]:w-[calc(100%-36px)] min-[1100px]:min-h-20.5 min-[1100px]:w-[min(calc(100%-48px),1360px)] min-[1100px]:gap-5">
      <a
        class="flex min-w-0 items-center gap-2.25 text-inherit no-underline min-[480px]:gap-3 min-[1100px]:shrink-0"
        href="#home"
        aria-label="শ্রীশ্রী রাধা-গোবিন্দ হরিসভা - হোম"
        @click="closeMenu"
      >
        <img
          class="size-11.5 shrink-0 rounded-[10px] border border-[#e2be68]/60 object-cover shadow-[0_4px_18px_rgb(3_8_18/28%)] min-[480px]:size-14.5 min-[480px]:rounded-xl"
          src="/logo.png"
          alt=""
          width="800"
          height="800"
        >
        <span class="grid min-w-0 gap-0.5">
          <span class="font-['Noto_Serif_Bengali','Hind_Siliguri',serif] text-[1.05rem] font-semibold leading-tight text-[#fffaf0] min-[480px]:text-[1.25rem]">শ্রীশ্রী রাধা-গোবিন্দ হরিসভা</span>
          <span class="truncate font-[Cinzel,Georgia,serif] text-[0.45rem] tracking-[0.07em] text-[#d7bd7d] min-[480px]:text-[0.61rem] min-[480px]:tracking-[0.13em]">SREE SREE RADHA GOVINDO HORISOVA</span>
        </span>
      </a>

      <button
        class="grid size-11 shrink-0 cursor-pointer place-content-center justify-items-center gap-1.25 rounded-[3px] border border-[#e2be68]/45 bg-transparent text-[#f3d992] min-[1100px]:hidden"
        type="button"
        :aria-expanded="isMenuOpen"
        aria-controls="primary-navigation"
        :aria-label="isMenuOpen ? 'মেনু বন্ধ করুন' : 'মেনু খুলুন'"
        @click="isMenuOpen = !isMenuOpen"
      >
        <span
          class="h-px w-4.75 bg-current transition-transform duration-200 motion-reduce:transition-none"
          :class="isMenuOpen ? 'translate-y-1.5 rotate-45' : ''"
        ></span>
        <span
          class="h-px w-4.75 bg-current transition-opacity duration-200 motion-reduce:transition-none"
          :class="isMenuOpen ? 'opacity-0' : ''"
        ></span>
        <span
          class="h-px w-4.75 bg-current transition-transform duration-200 motion-reduce:transition-none"
          :class="isMenuOpen ? '-translate-y-1.5 -rotate-45' : ''"
        ></span>
      </button>

      <nav
        id="primary-navigation"
        class="absolute inset-x-0 top-full max-h-[min(75vh,560px)] flex-col gap-0 overflow-y-auto border-t border-[#e2be68]/20 bg-[#101a2d] px-6     pb-5.5 pt-2.5 shadow-[0_16px_24px_rgb(5_12_24/20%)] min-[1100px]:static min-[1100px]:max-h-none min-[1100px]:flex-row min-[1100px]:items-center min-[1100px]:justify-end min-[1100px]:gap-[clamp(8px,0.9vw,15px)] min-[1100px]:overflow-visible min-[1100px]:border-t-0 min-[1100px]:bg-transparent min-[1100px]:p-0 min-[1100px]:shadow-none"
        :class="isMenuOpen ? 'flex' : 'hidden min-[1100px]:flex'"
        aria-label="প্রধান নেভিগেশন"
      >
        <a
          v-for="item in navItems"
          :key="item.href"
          class="relative block border-b border-white/10 px-1 py-3 text-base text-[#e4e0d7] no-underline transition-colors duration-150 hover:text-[#f3d992] focus-visible:text-[#f3d992] after:hidden after:scale-x-0 hover:after:scale-x-100 focus-visible:after:scale-x-100 motion-reduce:transition-none min-[1100px]:border-b-0 min-[1100px]:px-0 min-[1100px]:py-2.5 min-[1100px]:text-[0.88rem] min-[1100px]:after:absolute min-[1100px]:after:inset-x-0 min-[1100px]:after:bottom-0.75 min-[1100px]:after:block min-[1100px]:after:h-px min-[1100px]:after:bg-[#d9b866] min-[1100px]:after:content-[''] min-[1100px]:after:origin-left min-[1100px]:after:transition-transform min-[1100px]:after:duration-150 min-[1100px]:motion-reduce:after:transition-none"
          :href="item.href"
          @click="closeMenu"
        >
          {{ item.label }}
        </a>
        <a
          class="mt-4 inline-flex min-h-11.5 w-full items-center justify-center gap-1.75 rounded-[3px] border border-[#d6b45e] bg-[#e3c36f] px-4.5 text-base font-semibold text-[#171b24] no-underline transition-colors duration-150 hover:bg-transparent hover:text-[#fffaf0] focus-visible:bg-transparent focus-visible:text-[#fffaf0] motion-reduce:transition-none min-[1100px]:mt-0 min-[1100px]:min-h-10.5 min-[1100px]:w-auto min-[1100px]:px-4 min-[1100px]:text-[0.92rem]"
          href="#donation"
          @click="closeMenu"
        >
          <span class="text-[1.1rem] leading-none" aria-hidden="true">♡</span>
          অনুদান করুন
        </a>
      </nav>
    </div>
  </header>
</template>
