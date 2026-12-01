<script setup lang="ts">
import Arrows from "@/icon/Arrows.vue";
</script>

<style scoped>
.hero-intro {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  min-height: clamp(60rem, var(--size-max-screen-height), 86rem);
}
.intro-right {
  display: flex;
  flex-direction: column;
  border-left: var(--border-base);
}

.intro-left img {
  mix-blend-mode: multiply;
  width: 100%;
  height: 100%;
  object-fit: cover;
}

.intro-body {
  flex: 1;
  padding: 6.4rem clamp(3.2rem, 11vw, 15rem) 3.2rem;
}

.intro-body .title {
  letter-spacing: -0.02em;
  font-size: 4rem;
  font-weight: 600;
  line-height: 1;
  margin-bottom: 3.2rem;
}

.intro-body-btn {
  display: flex;
  align-items: center;
  width: fit-content;
  border: var(--border-base);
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

.intro-body-btn .lable {
  position: relative;
  padding: 1.4rem 1.6rem;
}
.slideshow {
  display: flex;
  align-items: center;
  justify-content: center;
  filter: saturate(0);
  flex: 0 0 20%;
  height: 11rem;
  background-image: url("../assets/wire-vertical.svg");
  background-repeat: repeat-y;
  background-size: max(0.9px, 0.09rem) 1.6rem;
  background-position: right top;
  transition: all 0.4s ease;
}

.slideshow:hover {
  filter: saturate(1);
}

.slideshow img {
  width: 11rem;
}

.partner-center,
.partner-top,
.partner-bottom {
  border-top: var(--border-base);
}

.partner-top {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-left: 3.2rem;
}

.horizital-right {
  display: flex;
}

.horizital-ctn {
  border-left: var(--border-base);
}

.horizital-ctn .left-svg {
  transform: scaleX(-1);
}

.partner-center {
  overflow: hidden;
}

.partner-track {
  width: calc(100% + 2px);
  display: flex;
}

.partner-bottom {
  padding: 0.8rem 3.2rem;
}

.partner-bottom span {
  color: var(--content-tertiary);
}
</style>
<template>
  <section class="hero-intro">
    <div class="intro-left">
      <img src="../assets/image/clients/Intro.avif" alt="" />
    </div>
    <div class="intro-right">
      <div class="intro-body">
        <h2 class="heading title">
          THE REPETITIVE PARTS OF MODELLING SHOULDN'T EAT YOUR DAY. HERON
          HANDLES THE FIDDLY, MANUAL WORK SO YOU CAN STAY FOCUSED ON THE DESIGN,
          NOT THE SOFTWARE.
        </h2>
        <a href="#" class="intro-body-btn">
          <span class="txt txt-font-mono txt-14 lable">Learn more</span>
          <div class="btn-fill-icon-inner">
            <Arrows class="btn-fill-icon-svg" />
          </div>
        </a>
      </div>
      <div class="intro-part">
        <div class="partner-top">
          <div class="horizital-left">
            <span class="txt txt-14 txt-font-mono"> clients </span>
          </div>
          <div class="horizital-right">
            <div class="horizital-ctn ctn-left btn-fill-icon-inner">
              <Arrows class="btn-fill-icon-svg left-svg" />
            </div>
            <div class="horizital-ctn btn-fill-icon-inner">
              <Arrows class="btn-fill-icon-svg" />
            </div>
          </div>
        </div>
        <div class="partner-center">
          <div class="partner-track">
            <div class="slideshow slideshow-one">
              <img src="../assets/image/clients/partner-11.png" alt="" />
            </div>
            <div class="slideshow slideshow-two">
              <img src="../assets/image/clients/partner-13.png" alt="" />
            </div>
            <div class="slideshow slideshow-three">
              <img src="../assets/image/clients/partner-15.png" alt="" />
            </div>
            <div class="slideshow slideshow-four">
              <img src="../assets/image/clients/partner-16.png" alt="" />
            </div>
            <div class="slideshow slideshow-five">
              <img src="../assets/image/clients/partner-17.png" alt="" />
            </div>
          </div>
        </div>
        <div class="partner-bottom">
          <span class="txt-12 txt-font-mono">
            Works natively inside the tools you already use, including Revit,
            Rhino, Archicad and SketchUp.
          </span>
        </div>
      </div>
    </div>
  </section>
</template>
