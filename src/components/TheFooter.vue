<script setup lang="ts">
import Arrows from "@/icon/Arrows.vue";
import H from "@/icon/H.vue";
import Filled from "@/icon/Filled.vue";
</script>

<style scoped>
.footer {
  border-top: var(--border-base);
}

.footer-main {
  display: grid;
  grid-template-columns: 1fr 2fr 1fr;
}

.footer-body,
.footer-head {
  border-right: var(--border-base);
}

.footer-head {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.footer-logo {
  display: flex;
  align-items: center;
  justify-content: center;
  min-height: 42.4rem;
}
.logo-innter {
  max-width: 25.8rem;
}

.second-series {
  border-top: var(--border-base);
  height: 18.2rem;
}

.form-wrap,
.subscribe-title {
  display: flex;
  flex-direction: column;
}

.form-wrap {
  justify-content: space-between;
}

.subscribe-title {
  gap: 1.8rem;
  color: var(--content-tertiary);
}

.footer-form-label {
  color: var(--content-granite-gray);
}

.subscribe-input {
  display: flex;
  justify-content: space-between;
  border-left-width: 0;
}

.subscribe-input input {
  flex: 1;
  padding: 0.8rem 0 0.8rem 1.6rem;
  border: var(--border-base);
  background-color: transparent;
}
.subscribe-input input::placeholder {
  color: #999999;
}

input:focus,
input:focus-visible {
  outline: none;
  box-shadow: none;
}

.subscribe-input input,
.btn-fill-icon-inner {
  transition: border-color 0.25s ease;
}

/* 当输入框聚焦时，联动改变输入框与按钮的边框颜色 */
.subscribe-input:focus-within input,
.subscribe-input:focus-within .btn-fill-icon-inner {
  border-color: var(--content-brand);
}

.btn-fill-icon-inner {
  width: 4.8rem;
  background-color: var(--bg-base);
  border: var(--border-base);
  border-left: none;
  border-right: none;
}

.arrows {
  color: var(--content-border);
}

.footer-body {
  display: flex;
  flex-direction: column;
}

.body-top,
.body-bottom {
  display: grid;
  grid-template-columns: repeat(3, minmax(0, 1fr));
}
.body-top {
  flex: 1;
}

.item-label {
  display: flex;
  flex-direction: column;
  gap: 2.5rem;
}

.menu-item {
  display: flex;
  flex-direction: column;
  gap: 1.6rem;
}

.current {
  color: var(--content-brand);
}

.address-title {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.consult {
  display: grid;
  grid-template-rows: repeat(2, minmax(0, 1fr));
}

.consult-title {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.business {
  border-bottom: var(--border-base);
}

.social {
  display: flex;
  flex-direction: column;
  justify-content: space-between;
}

.social-title {
  display: grid;
  grid-template-columns: 1fr 1fr;
}

.social-menu {
  display: flex;
  gap: 1.6rem;
  flex-direction: column;
}

/* Heron AI */
.footer-mask {
  border-top: var(--border-base);
  border-bottom: var(--border-base);
}

.hero-img {
  position: relative;
}

/* 回归文档流，依靠外层 3.2rem padding 留出四边标尺空间，同时由图片自然撑开高度 */
.center-image {
  position: relative;
  width: 100%;
  display: flex;
  align-items: center;
  justify-content: center;
}

.center-image img {
  display: block;
  width: 100%;
  height: auto;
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

/*最底部*/

.copyright-wrap {
  display: flex;
  justify-content: space-between;
}

.footer-copyright {
  border-right: var(--border-base);
  padding: 1.7rem 3.2rem 1.5rem;
}

.footer-copyright span {
  text-transform: uppercase;
  margin-bottom: 0px;
  font-family: var(--font-mono);
  font-size: 1.4rem;
  color: var(--content-tertiary);
}

.footer-copyright span a {
  color: var(--content-primary);
  text-decoration: underline;
  text-decoration-skip-ink: none;
  text-underline-offset: 0.3em;
}

.footer-policy {
  display: flex;
}

.policy-item {
  height: 100%;
  color: var(--content--primary);
  justify-content: center;
  align-items: center;
  padding-left: 2rem;
  padding-right: 2rem;
  display: flex;
  position: relative;
  text-decoration: none;
  transition: color 0.4s;
  border-left: var(--border-base);
}
</style>
<template>
  <div class="footer">
    <div class="footer-main">
      <div class="footer-head">
        <div class="title-wrap pd-1">
          <span class="heading h4"
            >An AI agent that works inside your design tools</span
          >
        </div>
        <div class="form-wrap second-series">
          <div class="subscribe-title pd-1">
            <span class="txt txt-font-mono txt-14 footer-form-label"
              >Subscribe</span
            >
            <span class="txt txt-16"
              >Want to see more cool websites like this? <br />
              Sign up for occasional updates from Bearplus.</span
            >
          </div>
          <div class="subscribe-input">
            <input
              type="text"
              class="txt txt-16"
              placeholder="Enter your email"
            />
            <button class="btn-fill-icon-inner">
              <Arrows class="btn-fill-icon-svg arrows" />
            </button>
          </div>
        </div>
      </div>
      <div class="footer-body">
        <div class="body-top">
          <div class="br pd-1 item-label">
            <span class="txt txt-font-mono txt-14 footer-form-label"
              >Company</span
            >
            <div class="menu-item">
              <a href="#" class="current">Home</a>
              <a href="#">About us</a>
              <a href="#">Contact us</a>
            </div>
          </div>
          <div class="br pd-1 item-label">
            <span class="txt txt-font-mono txt-14 footer-form-label"
              >Product</span
            >
            <div class="menu-item">
              <a href="#">Heron Chat Widget </a>
              <a href="#">Heron Dashboard</a>
              <a href="#">Pricing</a>
            </div>
          </div>
          <div class="pd-1 item-label">
            <span class="txt txt-font-mono txt-14 footer-form-label"
              >Resources</span
            >
            <div class="menu-item">
              <a href="#">Insights</a>
              <a href="#">AI Practices</a>
              <a href="#">Design Workflows</a>
            </div>
          </div>
        </div>
        <div class="body-bottom second-series">
          <div class="br pd-1 item-label">
            <span class="txt txt-font-mono txt-14 footer-form-label"
              >Address</span
            >
            <div class="address-title">
              <a>60 Martin Pl, Sydney, NSW 2000, Australia</a>
              <a>Direction</a>
            </div>
          </div>
          <div class="br consult">
            <div class="pd-1 business consult-title">
              <span class="txt txt-font-mono txt-14 footer-form-label"
                >New business</span
              >
              <a>business@bear.plus</a>
            </div>
            <div class="pd-1 consult-title">
              <span class="txt txt-font-mono txt-14 footer-form-label"
                >General inquiries</span
              >
              <a>hello@heronaiapp.com</a>
            </div>
          </div>
          <div class="pd-1 social">
            <span class="txt txt-font-mono txt-14 footer-form-label"
              >Social</span
            >
            <div class="social-title">
              <div class="left social-menu">
                <span>Website</span>
                <span>FWA</span>
                <span>Instagram</span>
              </div>
              <div class="right social-menu">
                <span> Dribbble</span>
                <span>Awwwards</span>
                <span>Linkedin</span>
              </div>
            </div>
          </div>
        </div>
      </div>
      <div class="footer-logo">
        <div class="logo-innter">
          <H class="footer-logo-path" />
        </div>
      </div>
    </div>
    <div class="footer-mask">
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
          <img src="../assets/image/Frame484.png" alt="" />
        </div>
      </div>
    </div>
    <div class="copyright-wrap">
      <div class="footer-copyright">
        <span class="txt-16 txt-reg txt">
          ©2026 HERON AI. All rights reserved. Concept Crafted by
          <a href="#">Bearplus</a>
        </span>
      </div>
      <div class="footer-policy">
        <a href="" class="policy-item">Privacy Policy</a>
        <a href="" class="policy-item">Terms & Conditions</a>
        <a href="" class="policy-item">Cookie Policy</a>
      </div>
    </div>
  </div>
</template>
