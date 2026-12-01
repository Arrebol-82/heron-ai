<script setup lang="ts">
import { ref, onMounted, onUnmounted } from "vue";
import Logo from "@/icon/Logo.vue";
import LogoFont from "@/icon/LogoFont.vue";

const isHidden = ref(false);
let lastScrollY = 0;

const handleScroll = () => {
  const currentScrollY = window.scrollY;

  // 1. 仍在页面最顶部区域（80px 内）时，强制保持显示
  if (currentScrollY <= 80) {
    isHidden.value = false;
    lastScrollY = currentScrollY;
    return;
  }

  // 2. 对比当前与上一次的滚动位置判断方向
  if (currentScrollY > lastScrollY) {
    isHidden.value = true; // 往下滚 -> 隐藏
  } else if (currentScrollY < lastScrollY) {
    isHidden.value = false; // 往上滚 -> 显示
  }

  lastScrollY = currentScrollY;
};

onMounted(() => {
  window.addEventListener("scroll", handleScroll, { passive: true });
});

onUnmounted(() => {
  window.removeEventListener("scroll", handleScroll);
});
</script>

<template>
  <header class="header-inner" :class="{ 'is-hidden': isHidden }">
    <div class="header-logo">
      <a href="#">
        <Logo class="logo" />
        <LogoFont class="logofont" />
      </a>
    </div>
    <div class="header-menu-wrap">
      <nav class="header-menu-inner">
        <button class="secondary-menu header-menu-item">
          <span class="txt-14 txt-font-mono">Product</span>
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="100%"
            viewBox="0 0 6 6"
            fill="none"
          >
            <path
              d="M5.46686 0V5.33333H0"
              stroke="currentColor"
              stroke-linejoin="round"
            ></path>
          </svg>
        </button>
        <a href="#" class="header-menu-item">
          <span class="txt-14 txt-font-mono">Pricing</span>
        </a>
        <button class="secondary-menu header-menu-item">
          <span class="txt-14 txt-font-mono">Resources</span>
          <svg
            xmlns="http://www.w3.org/2000/svg"
            width="100%"
            viewBox="0 0 6 6"
            fill="none"
          >
            <path
              d="M5.46686 0V5.33333H0"
              stroke="currentColor"
              stroke-linejoin="round"
            ></path>
          </svg>
        </button>
        <a href="#" class="header-menu-item">
          <span class="txt-14 txt-font-mono">About</span>
        </a>
      </nav>
      <a href="#" class="header-contact">
        <span class="txt-14 txt-font-mono">contact us</span>
        <svg
          width="100%"
          viewBox="0 0 20 20"
          fill="none"
          xmlns="http://www.w3.org/2000/svg"
        >
          <path
            d="M11.875 14.375L16.25 9.93818L11.875 5.625M16.25 9.93818H2.5"
            stroke="currentColor"
            stroke-width="1.5"
          ></path>
        </svg>
      </a>
    </div>
  </header>
</template>

<style scoped>
.header-inner {
  position: fixed;
  top: 0.8rem;
  left: 0.8rem;
  right: 0.8rem;
  z-index: 50;
  min-height: 6.6rem;
  background-image: url("../assets/bg.svg");
  background-repeat: repeat;
  background-position: top left;
  background-size: auto;
  border-bottom: var(--border-base);
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  /* 只对 transform 做过渡动画 */
  transition: transform 0.3s ease;
}

/* 隐藏状态：自身高度 + 顶部 0.8rem 缝隙全部移出视口 */
.header-inner.is-hidden {
  transform: translateY(calc(-100% - 1rem));
}

.header-logo {
  align-items: center;
  padding-top: 1.2rem;
  padding-bottom: 1.2rem;
  padding-left: 3.2rem;
}

.header-logo a {
  display: flex;
  gap: 1rem;
}

.header-logo .logo {
  width: 3.8rem;
}

.header-logo .logofont {
  width: 11rem;
}

.header-menu-wrap {
  display: grid;
  grid-template-columns: minmax(0, 4fr) minmax(0, 1.2fr);
}

.header-menu-inner {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
  color: var(--content-tertiary);
}

.header-menu-inner > * + *,
.header-menu-wrap,
.header-contact {
  border-left: var(--border-base);
}

.header-menu-item {
  display: flex;
  padding: 1.2rem;
}

.secondary-menu {
  position: relative;
}

.secondary-menu svg {
  position: absolute;
  bottom: 0.6rem;
  right: 0.6rem;
  color: var(--content-tertiary);
  width: 0.6rem;
  height: 0.6rem;
}

.header-contact {
  display: flex;
  justify-content: space-between;
  color: var(--content-brand);
  padding: 1.2rem 0.4rem 0.4rem 1.2rem;
}

.header-contact svg {
  align-self: flex-end;
  width: 2rem;
  height: 2rem;
}
</style>
