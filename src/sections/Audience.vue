<script setup lang="ts">
import Audience_cross from "@/icon/Audience_cross.vue";
</script>

<style scoped>
.hero-intro {
  display: grid;
  grid-template-columns: repeat(2, minmax(0, 1fr));
  min-height: calc(100dvh - 1.6rem);
  border-top: var(--border-base);
}

.intro-right {
  display: flex;
  justify-content: space-between;
  flex-direction: column;
  border-left: var(--border-base);
}

.intro-left {
  position: relative;
  overflow: hidden;
}

.intro-left img {
  position: absolute;
  inset: 0;
  mix-blend-mode: multiply;
  width: 100%;
  height: 100%;
  object-fit: cover;
  object-position: 50% 100%;
}

.title-wrap {
  display: flex;
  flex-direction: column;
  gap: 1.6rem;
  padding: 3.2rem 15.4rem 6rem;
  color: var(--content-tertiary);
}

.faq-list {
  border-top: var(--border-base);
}

.listitem {
  cursor: pointer;
  display: flex;
  gap: 0.8rem;
  flex-direction: column;
  justify-content: space-between;
  padding: 2.4rem 3.2rem 2.4rem 15.4rem;
}

.listitem:hover .cross {
  color: var(--content-primary);
}

.listitem:not(:last-child) {
  background-image: url("../assets/wire-transversely.svg");
  background-repeat: repeat-x;
  background-size: 1.6rem max(0.9px, 0.09rem);
  background-position: left bottom;
}

.listitem-title {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.listitem-text {
  display: none;
}

.cross {
  display: flex;
  align-items: center;
  width: 2rem;
  color: var(--content-border);
  transition: color 0.4s;
}
</style>
<template>
  <section class="hero-intro">
    <div class="intro-left">
      <img src="../assets/image/Audience/Architects.jpg" alt="" />
    </div>
    <div class="intro-right">
      <div class="title-wrap">
        <span class="txt txt-font-mono txt-14">USE CASES</span>
        <h2 class="heading h2">
          MADE FOR <br />
          THE PEOPLE IN <br />
          THE MODEL
        </h2>
      </div>
      <div class="usecase-faq-list">
        <div class="faq-list">
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Architects</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Interior Designers</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Landscape Architects</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Engineers</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">BIM Managers</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Drafters</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Design Leads</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
          <div class="listitem">
            <div class="listitem-title">
              <span class="heading h6">Small Firms</span>
              <Audience_cross class="cross" />
            </div>
            <div class="listitem-text">
              Hand the repetitive modeling to Heron and keep your focus on
              design.
            </div>
          </div>
        </div>
      </div>
    </div>
  </section>
</template>
