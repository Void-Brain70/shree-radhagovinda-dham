<script setup>
import { ref } from 'vue'

const isMenuOpen = ref(false)

const navItems = [
  { label: 'হোম', href: '#home' },
  { label: 'মন্দির পরিচিতি', href: '#temple' },
  { label: 'বাংলা পঞ্জিকা', href: '#calendar' },
  { label: 'পূজা ও উৎসব', href: '#festivals' },
  { label: 'অনুদান', href: '#donation' },
  { label: 'আর্থিক প্রতিবেদন', href: '#reports' },
  { label: 'ধর্মীয় বাণী', href: '#teachings' },
  { label: 'গ্যালারি', href: '#gallery' },
  { label: 'যোগাযোগ', href: '#contact' },
]

function closeMenu() {
  isMenuOpen.value = false
}
</script>

<template>
  <header class="site-header">
    <div class="devotional-bar">
      <span class="devotional-bar__mantra">॥ जय श्री राधे कृष्ण ॥</span>
      <span class="devotional-bar__message">ভক্তির বন্ধনে, সেবার অঙ্গনে</span>
    </div>

    <div class="header-content">
      <a class="brand" href="#home" aria-label="শ্রী রাধাগোবিন্দ ধাম - হোম" @click="closeMenu">
        <img class="brand__logo" src="/logo.png" alt="" width="58" height="58">
        <span class="brand__copy">
          <span class="brand__bengali">শ্রী রাধাগোবিন্দ ধাম</span>
          <span class="brand__english">SHREE RADHAGOVINDA DHAM</span>
        </span>
      </a>

      <button
        class="menu-toggle"
        type="button"
        :aria-expanded="isMenuOpen"
        aria-controls="primary-navigation"
        :aria-label="isMenuOpen ? 'মেনু বন্ধ করুন' : 'মেনু খুলুন'"
        @click="isMenuOpen = !isMenuOpen"
      >
        <span></span>
        <span></span>
        <span></span>
      </button>

      <nav
        id="primary-navigation"
        class="primary-navigation"
        :class="{ 'primary-navigation--open': isMenuOpen }"
        aria-label="প্রধান নেভিগেশন"
      >
        <a
          v-for="item in navItems"
          :key="item.href"
          class="navigation-link"
          :href="item.href"
          @click="closeMenu"
        >
          {{ item.label }}
        </a>
        <a class="navigation-donate" href="#donation" @click="closeMenu">
          <span aria-hidden="true">♡</span>
          অনুদান করুন
        </a>
      </nav>
    </div>
  </header>
</template>

<style scoped>
.site-header {
  position: sticky;
  z-index: 20;
  top: 0;
  color: #f8f4e9;
  background: #101a2d;
  box-shadow: 0 8px 28px rgb(5 12 24 / 16%);
}

.devotional-bar {
  display: flex;
  min-height: 34px;
  align-items: center;
  justify-content: center;
  gap: 12px;
  padding: 5px 20px;
  color: #f3d992;
  background: #0a1221;
  font-family: "Noto Serif Devanagari", "Hind Siliguri", serif;
  font-size: 0.77rem;
  letter-spacing: 0.035em;
  text-align: center;
}

.devotional-bar__message {
  color: #d7d2c5;
  font-family: "Hind Siliguri", sans-serif;
}

.header-content {
  display: flex;
  width: min(calc(100% - 48px), 1360px);
  min-height: 82px;
  align-items: center;
  justify-content: space-between;
  gap: 20px;
  margin: 0 auto;
}

.brand {
  display: inline-flex;
  min-width: max-content;
  align-items: center;
  gap: 12px;
  color: inherit;
  text-decoration: none;
}

.brand__logo {
  display: block;
  width: 58px;
  height: 58px;
  flex: 0 0 auto;
  border: 1px solid rgb(226 190 104 / 58%);
  border-radius: 12px;
  object-fit: cover;
  box-shadow: 0 4px 18px rgb(3 8 18 / 28%);
}

.brand__copy {
  display: grid;
  gap: 2px;
}

.brand__bengali {
  color: #fffaf0;
  font-family: "Noto Serif Bengali", "Hind Siliguri", serif;
  font-size: 1.25rem;
  font-weight: 600;
  line-height: 1.25;
}

.brand__english {
  color: #d7bd7d;
  font-family: Cinzel, Georgia, serif;
  font-size: 0.61rem;
  letter-spacing: 0.13em;
}

.primary-navigation {
  display: flex;
  align-items: center;
  justify-content: flex-end;
  gap: clamp(8px, 0.9vw, 15px);
}

.navigation-link {
  position: relative;
  padding: 10px 0;
  color: #e4e0d7;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.88rem;
  text-decoration: none;
  transition: color 160ms ease;
}

.navigation-link::after {
  position: absolute;
  right: 0;
  bottom: 3px;
  left: 0;
  height: 1px;
  background: #d9b866;
  content: "";
  transform: scaleX(0);
  transform-origin: left;
  transition: transform 160ms ease;
}

.navigation-link:hover,
.navigation-link:focus-visible {
  color: #f3d992;
}

.navigation-link:hover::after,
.navigation-link:focus-visible::after {
  transform: scaleX(1);
}

.navigation-donate {
  display: inline-flex;
  min-height: 42px;
  align-items: center;
  justify-content: center;
  gap: 7px;
  padding: 0 16px;
  border: 1px solid #d6b45e;
  border-radius: 3px;
  color: #171b24;
  background: #e3c36f;
  font-family: "Hind Siliguri", sans-serif;
  font-size: 0.92rem;
  font-weight: 600;
  text-decoration: none;
  transition: background-color 160ms ease, color 160ms ease;
}

.navigation-donate:hover,
.navigation-donate:focus-visible {
  color: #fffaf0;
  background: transparent;
}

.navigation-donate span {
  font-size: 1.1rem;
  line-height: 1;
}

.menu-toggle {
  display: none;
}

@media (max-width: 1100px) {
  .header-content {
    width: calc(100% - 36px);
    gap: 14px;
  }

  .primary-navigation {
    gap: 9px;
  }

  .navigation-link,
  .navigation-donate {
    font-size: 0.8rem;
  }

  .navigation-donate {
    padding: 0 10px;
  }
}

@media (max-width: 1100px) {
  .header-content {
    min-height: 74px;
  }

  .menu-toggle {
    display: grid;
    width: 44px;
    height: 44px;
    align-content: center;
    justify-items: center;
    gap: 5px;
    border: 1px solid rgb(226 190 104 / 45%);
    border-radius: 3px;
    color: #f3d992;
    background: transparent;
    cursor: pointer;
  }

  .menu-toggle span {
    width: 19px;
    height: 1px;
    background: currentColor;
  }

  .primary-navigation {
    position: absolute;
    top: 100%;
    right: 0;
    left: 0;
    display: none;
    max-height: min(75vh, 560px);
    overflow-y: auto;
    align-items: stretch;
    flex-direction: column;
    gap: 0;
    padding: 10px 24px 22px;
    border-top: 1px solid rgb(226 190 104 / 18%);
    background: #101a2d;
    box-shadow: 0 16px 24px rgb(5 12 24 / 20%);
  }

  .primary-navigation--open {
    display: flex;
  }

  .navigation-link {
    padding: 12px 4px;
    border-bottom: 1px solid rgb(255 255 255 / 8%);
    font-size: 1rem;
  }

  .navigation-link::after {
    display: none;
  }

  .navigation-donate {
    align-self: flex-start;
    margin-top: 16px;
    padding: 0 18px;
    font-size: 1rem;
  }
}

@media (max-width: 480px) {
  .devotional-bar {
    gap: 7px;
    padding-right: 10px;
    padding-left: 10px;
    font-size: 0.68rem;
  }

  .header-content {
    width: calc(100% - 28px);
  }

  .brand {
    gap: 9px;
  }

  .brand__logo {
    width: 46px;
    height: 46px;
    border-radius: 10px;
  }

  .brand__bengali {
    font-size: 1.05rem;
  }

  .brand__english {
    font-size: 0.45rem;
    letter-spacing: 0.07em;
  }
}

@media (prefers-reduced-motion: reduce) {
  *,
  *::before,
  *::after {
    scroll-behavior: auto !important;
    transition-duration: 0.01ms !important;
  }
}
</style>
