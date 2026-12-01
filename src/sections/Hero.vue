<script setup lang="ts">
import Filled from "@/icon/Filled.vue";
</script>

<template>
  <section class="hero">
    <div class="hero-inner">
      <div class="hero-img">
        <div class="frame frame-top"></div>
        <div class="frame frame-left">
          <Filled class="svg svg-top" />
          <div class="content"></div>
          <Filled class="svg svg-bottom" />
        </div>
        <div class="frame frame-right">
          <Filled class="svg svg-top" />
          <div class="content"></div>
          <Filled class="svg svg-bottom" />
        </div>
        <div class="frame frame-bottom"></div>
        <div class="center-image">
          <img src="../assets/image/Full.webp" alt="" />
        </div>
      </div>
      <div class="hero-content">
        <div class="hero-title">
          <h1 class="heading">
            An AI agent that works inside your design tools
          </h1>
        </div>
        <div class="hero-sub">
          <div class="sub-inner">
            <div class="sub-left">
              <span class="txt-16 txt-reg txt">
                Heron reviews your model, identifies issues, and proposes
                solutions. Upon approval, it edits automatically. Concept
                crafted by <a href="#">Bearplus</a> , the award‑winning design
                agency.
              </span>
            </div>
            <div class="sub-btn">
              <span class="txt-14 txt-font-mono">Discover more</span>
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
            </div>
          </div>
          <div class="hero-work">
            <div class="work-inner">
              <div class="work-item">
                <!-- <svg></svg> -->
                <span class="txt-14 txt-font-mono">Faster iterations</span>
              </div>
              <div class="work-item">
                <!-- <svg></svg> -->
                <span class="txt-14 txt-font-mono">Less busywork</span>
              </div>
              <div class="work-item">
                <!-- <svg></svg> -->
                <span class="txt-14 txt-font-mono">Fewer mistakes</span>
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>

<style scoped>
.hero {
  display: flex;
  flex-direction: column;
  padding-top: var(--size-padding-hero);
  min-height: var(--size-max-screen-height);
}

.hero-inner {
  flex: 1;
  display: grid;
  grid-template-rows: 1fr auto;
}

.hero-img {
  position: relative;
  padding: 3.2rem;
}

/* 1. 让图片容器脱离文档流，四边精准内缩 3.2rem 贴合四条标尺内边缘 */
.center-image {
  position: absolute;
  inset: 3.2rem;
  display: flex;
  align-items: center;
  justify-content: center;
}

/* 2. 限制图片最大宽高不超过内框，保持原比例不拉伸、不模糊 */
.center-image img {
  max-width: 100%;
  max-height: 100%;
  object-fit: contain;
}

.frame {
  position: absolute;
  text-align: center;
}

.frame-top {
  width: 100%;
  height: 3.2rem;
  padding: 0 3.2rem;
  top: 0;
  left: 0;
  background-image: url("../assets/bg-border-vertical.svg");
  background-position: center center;
  background-repeat: repeat-x;
  background-size: 0.8rem 0.9rem;
  background-origin: content-box;
  background-clip: content-box;
}

.frame-left {
  display: flex;
  align-items: center;
  flex-direction: column;
  width: 3.2rem;
  height: 100%;
  top: 0;
  left: 0;
}

.frame-left .content {
  width: 100%;
  flex: 1;
  background-image: url("../assets/bg-border-across.svg");
  background-position: top center;
  background-repeat: repeat-y;
  background-size: 0.8rem 0.9rem;
  margin: 0.8rem;
}

.frame-left .svg {
  width: 1.2rem;
  color: var(--content-primary);
}

.frame-left .svg-top {
  padding-top: 1rem;
}

.frame-left .svg-bottom {
  padding-bottom: 1rem;
}

.frame-right {
  display: flex;
  align-items: center;
  flex-direction: column;
  width: 3.2rem;
  height: 100%;
  top: 0;
  right: 0;
}

.frame-right .content {
  width: 100%;
  flex: 1;
  background-image: url("../assets/bg-border-across.svg");
  background-position: top center;
  background-repeat: repeat-y;
  background-size: 0.8rem 0.9rem;
  margin: 0.8rem;
}

.frame-right .svg {
  width: 1.2rem;
  color: var(--content-primary);
}

.frame-right .svg-top {
  padding-top: 1rem;
}

.frame-right .svg-bottom {
  padding-bottom: 1rem;
}

.frame-bottom {
  width: 100%;
  height: 3.2rem;
  padding: 0 3.2rem;
  bottom: 0;
  left: 0;
  background-image: url("../assets/bg-border-vertical.svg");
  background-position: center center;
  background-repeat: repeat-x;
  background-size: 0.8rem 0.9rem;
  background-origin: content-box;
  background-clip: content-box;
}

.hero-content {
  display: grid;
  grid-template-columns: minmax(0, 7fr) minmax(0, 5fr);
  border-top: var(--content-border) var(--size-border) solid;
  border-bottom: var(--content-border) var(--size-border) solid;
}

.hero-title {
  padding: 2.4rem 3.2rem;
  border-right: var(--content-border) var(--size-border) solid;
}

.heading {
  font-size: 5.6rem;
  line-height: 1;
  letter-spacing: -0.02em;
  text-transform: uppercase;
  margin-top: 0;
  margin-bottom: 0;
  font-weight: 700;
}

.hero-sub {
  display: flex;
  flex-direction: column;
}

.sub-inner {
  flex: 1;
  display: flex;
  border-bottom: var(--content-border) var(--size-border) solid;
}

.sub-left {
  flex: 1;
  padding: 1.6rem;
  color: var(--content-primary);
}

.sub-left a {
  font-weight: 600;
  text-decoration: underline;
  text-decoration-skip-ink: none;
  text-underline-offset: 0.3em;
}

.sub-btn {
  display: flex;
  gap: 2rem;
  justify-content: space-between;
  white-space: nowrap;
  color: var(--content-brand);
  border-left: var(--content-border) var(--size-border) solid;
  padding: 1.2rem 0.4rem 0.4rem 1.2rem;
}

.sub-btn svg {
  align-self: flex-end;
  width: 2rem;
  height: 2rem;
  flex-shrink: 0;
}

.hero-work {
  padding: 1.2rem 0;
}

.work-inner {
  display: flex;
  gap: 2rem;
  padding-right: 1.6rem;
}

.work-item span {
  color: var(--content-tertiary);
}
</style>
