<script setup lang="ts">
import Arrows from "@/icon/Arrows.vue";
</script>

<style scoped>
.cta {
  border-top: var(--border-base);
}

.cta-head,
.cta-main {
  background-image: url("../assets/wire-transversely.svg");
  background-repeat: repeat-x;
  background-size: 1.6rem max(0.9px, 0.09rem);
  background-position: left bottom;
}

.cta-head,
.cta-main,
.cta-deco {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
}

.cta-head {
  min-height: 9.6rem;
}

.head-item {
  display: flex;
  color: var(--content-tertiary);
  padding: 0.8rem;
}
.text-end {
  margin-top: auto;
}

.left-grid {
  background-image: url("../assets/wire-vertical.svg");
  background-repeat: repeat-y;
  background-size: max(0.9px, 0.09rem) 1.6rem;
  background-position: right top;
}

.head-main {
  display: flex;
  flex-direction: column;
  align-items: center;
  text-align: center;
  justify-content: space-between;
  gap: 1.6rem;
  padding: 3.2rem;
}

.intro-body-btn .lable {
  color: white;
  background-color: var(--content-brand);
  position: relative;
  padding: 1.4rem 1.6rem;
}

.intro-body-btn {
  display: flex;
  width: fit-content;
}

.intro-body-btn .lable::after {
  width: var(--size-border);
  height: calc(100% - 1rem);
  position: absolute;
  top: 50%;
  left: 100%;
  color: var(--content-border);
  content: "";
  background:
    linear-gradient(currentColor 0 0) top center / var(--size-border) 0.6rem
      no-repeat,
    linear-gradient(currentColor 0 0) center 28% / var(--size-border)
      var(--size-border) no-repeat,
    linear-gradient(currentColor 0 0) center / var(--size-border) 0.6rem
      no-repeat,
    linear-gradient(currentColor 0 0) center 72% / var(--size-border)
      var(--size-border) no-repeat,
    linear-gradient(currentColor 0 0) bottom center / var(--size-border) 0.6rem
      no-repeat;
  transform: translateY(-50%);
  transition: color 0.48s cubic-bezier(0.625, 0.05, 0, 1);
}

.btn-fill-icon-inner {
  color: white;
  background-color: var(--content-brand);
}

.arrows {
  color: white;
}

.subhead {
  margin-bottom: 1.6rem;
  color: var(--content-tertiary);
}

.deco-img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: center center;
  transform: translateX(1px);
  mix-blend-mode: multiply;
}
</style>
<template>
  <div class="cta">
    <div class="cta-head">
      <div class="head-item left-grid">
        <span class="txt txt-font-mono txt-12 text-end">[0,246]</span>
      </div>
      <div class="head-item left-grid">
        <span class="txt txt-font-mono txt-12"> [831,0]</span>
      </div>
      <div class="head-item">
        <span class="txt txt-font-mono txt-12"> [2303,0]</span>
      </div>
    </div>
    <div class="cta-main">
      <div class="head-item left-grid">
        <span class="txt txt-font-mono txt-12 text-end">[0,544]</span>
      </div>
      <div class="left-grid head-main">
        <span class="heading h2">SEE WHAT HERON CAN DO IN YOUR MODEL</span>
        <span class="txt txt-16 txt-reg subhead"
          >Book a demo and we'll show Heron working inside one of your own
          projects.</span
        >
        <a href="#" class="intro-body-btn">
          <span class="txt txt-font-mono txt-14 lable">CONTACT US</span>
          <div class="btn-fill-icon-inner">
            <Arrows class="btn-fill-icon-svg arrows" />
          </div>
        </a>
      </div>
      <div></div>
    </div>
    <div class="cta-deco">
      <div class="left-grid"></div>
      <div class="left-grid">
        <img src="../assets/image/Cta-sketch.webp" alt="" class="deco-img" />
      </div>
      <div></div>
    </div>
  </div>
</template>
