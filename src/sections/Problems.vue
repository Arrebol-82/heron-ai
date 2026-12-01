<style scoped>
.problem-inner,
.problem-content {
  border-top: var(--border-base);
}

.problem-little {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 3.2rem 3.2rem 6.6rem;
}

.lable {
  margin-bottom: 1.6rem;
  color: var(--content-tertiary);
}

.little-right {
  color: var(--content-tertiary);
  max-width: 39.6rem;
}

.little-left {
  max-width: 83.4rem;
}

.disjointed,
.blind,
.slow {
  border-left: var(--border-base);
}

.title {
  font-size: 4.8rem;
  font-weight: 600;
  line-height: 1;
}

.problem-list {
  display: grid;
  grid-template-columns: repeat(4, minmax(0, 1fr));
}

.header-num {
  color: var(--content-disable);
}

.problem-header {
  display: flex;
  justify-content: space-between;
  padding: 1.6rem 3.2rem;
  background-image: url("../assets/wire-transversely.svg");
  background-repeat: repeat-x;
  background-size: 1.6rem max(1px, 0.1rem);
  background-position: left bottom;
}

.problem-img {
  display: flex;
  align-items: center;
  justify-content: center;
  height: 40.8rem;
  background-image: url("../assets/wire-transversely.svg");
  background-repeat: repeat-x;
  background-size: 1.6rem max(0.9px, 0.09rem);
  background-position: left bottom;
}

.problem-svg {
  width: 100%;
  max-width: 20rem;
  color: var(--content-border);
  will-change: opacity;
}

.problem-introduce {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
  min-height: 25rem;
  padding: 3.2rem;
}

.h5 {
  font-size: 2.8rem;
  font-weight: 600;
  line-height: 1;
}

.subheading {
  color: var(--content-tertiary);
}
</style>
<template>
  <div class="problem-inner">
    <div class="problem-little">
      <div class="little-left">
        <div class="lable">
          <span class="txt txt-font-mono txt-14">PROBLEMS</span>
        </div>
        <div class="title heading">
          Your design tools do what you tell them, nothing more
        </div>
      </div>
      <div class="little-right">
        <span class="txt-16 txt"
          >Design software is powerful but passive. It waits for every
          instruction, gives no advice, and can't act on its own, so all the
          repetitive work stays on you.</span
        >
      </div>
    </div>
    <div class="problem-content">
      <div class="problem-list">
        <div class="manual">
          <div class="problem-header">
            <div class="header-title">
              <span class="txt txt-font-mono txt-14">Manual</span>
            </div>
            <div class="header-num">
              <span class="txt txt-font-mono txt-14">[01]</span>
            </div>
          </div>
          <div class="problem-main">
            <div class="problem-img">
              <Problesms1 class="problem-svg" />
            </div>
            <div class="problem-introduce">
              <div class="introduce-title">
                <span class="heading h5"
                  >Every <br />
                  change is <br />
                  on you</span
                >
              </div>
              <div class="introduce-subheading">
                <span class="txt txt-16 txt-reg subheading"
                  >You make each edit by hand, one at a time, even the ones
                  you've done a hundred times before.</span
                >
              </div>
            </div>
          </div>
        </div>
        <div class="disjointed">
          <div class="problem-header">
            <div class="header-title">
              <span class="txt txt-font-mono txt-14">disjointed</span>
            </div>
            <div class="header-num">
              <span class="txt txt-font-mono txt-14">[02]</span>
            </div>
          </div>
          <div class="problem-main">
            <div class="problem-img">
              <Problesms2 class="problem-svg" />
            </div>
            <div class="problem-introduce">
              <div class="introduce-title">
                <span class="heading h5"
                  >AI help <br />
                  sits outside <br />
                  your model</span
                >
              </div>
              <div class="introduce-subheading">
                <span class="txt txt-16 txt-reg subheading"
                  >Generic AI tools can't see your project, so you keep copying,
                  pasting, and re‑explaining the same context.</span
                >
              </div>
            </div>
          </div>
        </div>
        <div class="blind">
          <div class="problem-header">
            <div class="header-title">
              <span class="txt txt-font-mono txt-14">blind</span>
            </div>
            <div class="header-num">
              <span class="txt txt-font-mono txt-14">[03]</span>
            </div>
          </div>
          <div class="problem-main">
            <div class="problem-img">
              <Problesms3 class="problem-svg" />
            </div>
            <div class="problem-introduce">
              <div class="introduce-title">
                <span class="heading h5"
                  >Nothing <br />
                  watches for <br />
                  problems</span
                >
              </div>
              <div class="introduce-subheading">
                <span class="txt txt-16 txt-reg subheading"
                  >Issues sit quietly in your model until you happen to spot
                  them, if you spot them at all.</span
                >
              </div>
            </div>
          </div>
        </div>
        <div class="slow">
          <div class="problem-header">
            <div class="header-title">
              <span class="txt txt-font-mono txt-14">slow</span>
            </div>
            <div class="header-num">
              <span class="txt txt-font-mono txt-14">[04]</span>
            </div>
          </div>
          <div class="problem-main">
            <div class="problem-img">
              <Problesms4 class="problem-svg" />
            </div>
            <div class="problem-introduce">
              <div class="introduce-title">
                <span class="heading h5"
                  >Small <br />
                  tasks pile up into<br />
                  lost days</span
                >
              </div>
              <div class="introduce-subheading">
                <span class="txt txt-16 txt-reg subheading"
                  >The fiddly work that fills your week is exactly the work
                  software should be doing for you.</span
                >
              </div>
            </div>
          </div>
        </div>
      </div>
    </div>
  </div>
</template>
<script setup lang="ts">
import Problesms1 from "../icon/Problesms1.vue";
import Problesms2 from "../icon/Problesms2.vue";
import Problesms3 from "../icon/Problesms3.vue";
import Problesms4 from "../icon/Problesms4.vue";
</script>
