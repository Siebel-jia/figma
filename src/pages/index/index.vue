<template>
  <view class="page-container">
    <view class="header-section">
      <text class="main-title">Design your own card here!</text>
      <view class="divider-line"></view>
      <image class="header-image" src="https://picsum.photos/800/400?random=1" mode="aspectFill" />
    </view>

    <view class="thumbnail-card">
      <view class="card-shadow"></view>
      <view class="bounding-headline">
        <view class="corner tl"></view>
        <view class="corner tr"></view>
        <view class="corner bl"></view>
        <view class="corner br"></view>
        <text class="card-title">Figma basics</text>
      </view>
      <view class="card-content">
        <view class="illo illo-1"></view>
        <view class="illo illo-2"></view>
        <view class="cursor-label label-1">
          <view class="cursor-icon"></view>
        </view>
        <view class="cursor-label label-2">
          <view class="cursor-icon"></view>
        </view>
        <view class="cursor-label label-3">
          <view class="cursor-icon"></view>
        </view>
      </view>
    </view>

    <view class="about-section">
      <view class="section-icon ellipse-1"></view>
      <view class="section-icon ellipse-2"></view>
      <text class="section-title">Meet Figma, in 3 minutes</text>
      <text class="section-desc">This space is for learning the basics of Figma, and to practice on some sample designs.</text>
    </view>

    <view class="whats-in-section">
      <text class="section-desc">Check out the examples below. They're for you to hack up, replicate, and make your own.</text>
      <view class="image-grid">
        <image class="image-item" src="https://picsum.photos/300/200?random=2" mode="aspectFill" />
        <image class="image-item" src="https://picsum.photos/300/200?random=3" mode="aspectFill" />
        <image class="image-item" src="https://picsum.photos/300/200?random=4" mode="aspectFill" />
      </view>
      <view class="divider-line"></view>
    </view>

    <view class="practice-section">
      <view class="section-shadow"></view>
      <view class="bounding-headline">
        <view class="corner tl"></view>
        <view class="corner tr"></view>
        <view class="corner bl"></view>
        <view class="corner br"></view>
        <text class="card-title">Practice designs</text>
      </view>
      <view class="practice-content">
        <view class="vector-illustration"></view>
        <view class="pen-icon"></view>
        <view class="cursor-label label-4">
          <view class="cursor-icon"></view>
        </view>
      </view>
    </view>

    <view class="homepage-section">
      <view class="header-bar">
        <text class="logo">World Peas</text>
        <view class="nav-links">
          <text class="nav-link">Shop</text>
          <text class="nav-link">Newstand</text>
          <text class="nav-link">Who we are</text>
          <text class="nav-link">My profile</text>
        </view>
        <view class="cart-btn">
          <text class="cart-text">Basket (3)</text>
        </view>
      </view>
      
      <view class="hero-section">
        <text class="hero-title">We're <text class="bold-text">farmers</text>, <text class="bold-text">purveyors</text>, and <text class="bold-text">eaters</text> of organically grown food.</text>
        <view class="cta-btn">
          <text class="cta-text">Browse our shop</text>
        </view>
      </view>

      <view class="content-section">
        <text class="content-title">WHAT WE BELIEVE</text>
        <text class="content-text">We believe in produce. Tasty produce. Produce like:

Apples. Oranges. Limes. Lemons. Guavas. Carrots. Cucumbers. Jicamas. Cauliflowers. Brussels sprouts. Shallots. Japanese eggplants. Asparagus. Artichokes—Jerusalem artichokes, too. Radishes. Broccoli. Baby broccoli. Broccolini. Bok choy. Scallions. Ginger. Cherries. Raspberries. Cilantro. Parsley. Dill.

What are we forgetting?

Oh! Onions. Yams. Avocados. Lettuce. Arugula (to some, "rocket"). Persian cucumbers, in addition to aforementioned "normal" cucumbers. Artichokes. Zucchinis. Pumpkins. Squash (what some cultures call pumpkins). Sweet potatoes and potato-potatoes. Jackfruit. Monk fruit. Fruit of the Loom. Fruits of our labor (this website). Sorrel. Pineapple. Mango. Gooseberries. Blackberries. Tomatoes. Heirloom tomatoes. Beets. Chives. Corn. Endive. Escarole, which, we swear, we're vendors of organic produce, but if you asked us to describe what escaroles are...</text>
      </view>

      <view class="image-section">
        <image class="large-image" src="https://picsum.photos/800/360?random=5" mode="aspectFill" />
        <text class="image-caption"><text class="caption-bold">Central California</text> — The person who grew these was located in Central California and, er, hopefully very well-compensated.</text>
      </view>

      <image class="side-image" src="https://picsum.photos/800/200?random=6" mode="aspectFill" />
    </view>

    <view class="shopping-cart-section">
      <view class="cart-item">
        <image class="item-image" src="https://picsum.photos/160/160?random=7" mode="aspectFill" />
        <view class="item-info">
          <text class="item-name">Heirloom tomato</text>
          <text class="item-price">$5.99</text>
          <text class="item-unit">$5.99 / lb</text>
          <view class="quantity-input">
            <text class="quantity-text">1 lb</text>
            <view class="arrow-icon"></view>
          </view>
        </view>
      </view>

      <view class="cart-item">
        <image class="item-image" src="https://picsum.photos/160/160?random=8" mode="aspectFill" />
        <view class="item-info">
          <text class="item-name">Organic ginger</text>
          <text class="item-price">$6.50</text>
          <text class="item-unit">$12.99 / lb</text>
          <view class="quantity-input">
            <text class="quantity-text">0.5 lb</text>
            <view class="arrow-icon"></view>
          </view>
        </view>
      </view>

      <view class="cart-item">
        <image class="item-image" src="https://picsum.photos/160/160?random=9" mode="aspectFill" />
        <view class="item-info">
          <text class="item-name">Sweet onion</text>
          <text class="item-price">$3.00</text>
          <text class="item-unit">$3.00 / lb</text>
          <view class="quantity-input">
            <text class="quantity-text">1 lb</text>
            <view class="arrow-icon"></view>
          </view>
        </view>
      </view>

      <view class="cart-summary">
        <text class="summary-label">Subtotal</text>
        <text class="summary-value">$15.49</text>
        <text class="summary-label">Shipping</text>
        <text class="summary-value">$0.00</text>
        <view class="summary-divider"></view>
        <text class="summary-label total">Total</text>
        <text class="summary-value total">$15.49</text>
        <view class="checkout-btn">
          <text class="checkout-text">Check out</text>
        </view>
      </view>
    </view>
  </view>
</template>

<script setup lang="ts">
import { ref } from 'vue'
</script>

<style lang="scss">
.page-container {
  padding: 24rpx;
  background-color: #ffffff;
  min-height: 100vh;
}

.header-section {
  margin-bottom: 32rpx;
}

.main-title {
  font-size: 48rpx;
  font-weight: 700;
  color: #1a1a1a;
  display: block;
  margin-bottom: 16rpx;
}

.divider-line {
  height: 6rpx;
  background-color: #1a1a1a;
  margin: 24rpx 0;
}

.header-image {
  width: 100%;
  height: 400rpx;
  border-radius: 8rpx;
  margin-top: 16rpx;
}

.thumbnail-card {
  background-color: #fafafa;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-bottom: 32rpx;
  position: relative;
}

.card-shadow {
  position: absolute;
  inset: 8rpx;
  background-color: rgba(0, 0, 0, 0.05);
  border-radius: 12rpx;
  z-index: 0;
}

.bounding-headline {
  position: relative;
  border: 4rpx solid #1a1a1a;
  padding: 16rpx;
  margin-bottom: 24rpx;
  z-index: 1;
}

.corner {
  position: absolute;
  width: 24rpx;
  height: 24rpx;
  border: 4rpx solid #1a1a1a;
  background-color: #fafafa;
}

.corner.tl {
  top: -4rpx;
  left: -4rpx;
  border-right: none;
  border-bottom: none;
}

.corner.tr {
  top: -4rpx;
  right: -4rpx;
  border-left: none;
  border-bottom: none;
}

.corner.bl {
  bottom: -4rpx;
  left: -4rpx;
  border-right: none;
  border-top: none;
}

.corner.br {
  bottom: -4rpx;
  right: -4rpx;
  border-left: none;
  border-top: none;
}

.card-title {
  font-size: 36rpx;
  font-weight: 700;
  color: #1a1a1a;
}

.card-content {
  position: relative;
  z-index: 1;
  min-height: 300rpx;
}

.illo {
  width: 120rpx;
  height: 120rpx;
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
}

.illo-1 {
  position: absolute;
  top: 0;
  left: 0;
}

.illo-2 {
  position: absolute;
  top: 0;
  right: 0;
}

.cursor-label {
  border: 4rpx solid #1a1a1a;
  padding: 8rpx 16rpx;
  display: inline-flex;
  align-items: center;
}

.cursor-icon {
  width: 40rpx;
  height: 40rpx;
}

.label-1 {
  position: absolute;
  top: 140rpx;
  left: 0;
  background-color: #ffe082;
}

.label-2 {
  position: absolute;
  top: 140rpx;
  right: 0;
  background-color: #ffcc80;
}

.label-3 {
  position: absolute;
  bottom: 0;
  left: 50%;
  transform: translateX(-50%);
  background-color: #fff9c4;
}

.about-section {
  background-color: #fafafa;
  padding: 32rpx;
  border-radius: 16rpx;
  margin-bottom: 32rpx;
  position: relative;
}

.section-icon {
  position: absolute;
  border: 4rpx solid #1a1a1a;
  border-radius: 50%;
}

.ellipse-1 {
  width: 40rpx;
  height: 40rpx;
  top: 16rpx;
  right: 16rpx;
}

.ellipse-2 {
  width: 32rpx;
  height: 32rpx;
  top: 32rpx;
  right: 32rpx;
}

.section-title {
  font-size: 36rpx;
  font-weight: 700;
  color: #1a1a1a;
  display: block;
  margin-bottom: 16rpx;
}

.section-desc {
  font-size: 28rpx;
  color: #1a1a1a;
  line-height: 1.6;
}

.whats-in-section {
  background-color: #ffffff;
  padding: 32rpx;
  border-radius: 16rpx;
  margin-bottom: 32rpx;
}

.image-grid {
  display: flex;
  gap: 16rpx;
  margin: 24rpx 0;
}

.image-item {
  flex: 1;
  height: 200rpx;
  border-radius: 8rpx;
  box-shadow: 0 4rpx 12rpx rgba(0, 0, 0, 0.1);
}

.practice-section {
  background-color: #f5f5f5;
  padding: 24rpx;
  border-radius: 16rpx;
  margin-bottom: 32rpx;
  position: relative;
}

.section-shadow {
  position: absolute;
  inset: 8rpx;
  background-color: rgba(0, 0, 0, 0.03);
  border-radius: 12rpx;
  z-index: 0;
}

.practice-content {
  position: relative;
  z-index: 1;
  min-height: 200rpx;
}

.vector-illustration {
  width: 100%;
  height: 160rpx;
  background-size: contain;
  background-repeat: no-repeat;
  background-position: center;
}

.pen-icon {
  width: 48rpx;
  height: 48rpx;
  position: absolute;
  bottom: 0;
  right: 0;
}

.label-4 {
  position: absolute;
  bottom: 60rpx;
  right: 0;
  background-color: #ffe082;
}

.homepage-section {
  background-color: #fafafa;
  padding: 24rpx;
  border-radius: 16rpx;
  margin-bottom: 32rpx;
}

.header-bar {
  display: flex;
  align-items: center;
  justify-content: space-between;
  padding-bottom: 24rpx;
  border-bottom: 2rpx solid #e0e0e0;
  margin-bottom: 24rpx;
}

.logo {
  font-size: 36rpx;
  font-weight: 700;
  color: #4caf50;
}

.nav-links {
  display: flex;
  gap: 32rpx;
}

.nav-link {
  font-size: 28rpx;
  color: #1a1a1a;
}

.cart-btn {
  background-color: #4caf50;
  padding: 12rpx 24rpx;
  border-radius: 16rpx;
}

.cart-text {
  font-size: 26rpx;
  color: #ffffff;
  font-weight: 600;
}

.hero-section {
  text-align: center;
  padding: 48rpx 0;
}

.hero-title {
  font-size: 40rpx;
  color: #1a1a1a;
  line-height: 1.4;
  display: block;
  margin-bottom: 32rpx;
}

.bold-text {
  font-weight: 700;
}

.cta-btn {
  background-color: #4caf50;
  padding: 20rpx 48rpx;
  border-radius: 16rpx;
  display: inline-block;
}

.cta-text {
  font-size: 28rpx;
  color: #ffffff;
  font-weight: 600;
}

.content-section {
  padding: 24rpx 0;
}

.content-title {
  font-size: 24rpx;
  font-weight: 700;
  color: #1a1a1a;
  letter-spacing: 2rpx;
  display: block;
  margin-bottom: 16rpx;
}

.content-text {
  font-size: 26rpx;
  color: #1a1a1a;
  line-height: 1.6;
  white-space: pre-wrap;
}

.image-section {
  margin: 24rpx 0;
}

.large-image {
  width: 100%;
  height: 360rpx;
  background-color: #e0e0e0;
  border-radius: 8rpx;
  margin-bottom: 16rpx;
}

.image-caption {
  font-size: 26rpx;
  color: #1a1a1a;
  line-height: 1.6;
}

.caption-bold {
  font-weight: 600;
}

.side-image {
  width: 100%;
  height: 200rpx;
  background-color: #f5f5f5;
  border-radius: 8rpx;
  margin-top: 16rpx;
}

.shopping-cart-section {
  background-color: #fafafa;
  padding: 24rpx;
  border-radius: 16rpx;
}

.cart-item {
  display: flex;
  gap: 24rpx;
  background-color: #ffffff;
  border: 2rpx solid #e0e0e0;
  border-radius: 48rpx;
  padding: 20rpx;
  margin-bottom: 20rpx;
}

.item-image {
  width: 160rpx;
  height: 160rpx;
  border-radius: 32rpx;
}

.item-info {
  flex: 1;
  display: flex;
  flex-direction: column;
  justify-content: center;
}

.item-name {
  font-size: 28rpx;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 8rpx;
}

.item-price {
  font-size: 32rpx;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 4rpx;
}

.item-unit {
  font-size: 24rpx;
  color: #4caf50;
  margin-bottom: 12rpx;
}

.quantity-input {
  display: flex;
  align-items: center;
  gap: 12rpx;
  background-color: #fafafa;
  border: 2rpx solid #e0e0e0;
  border-radius: 40rpx;
  padding: 8rpx 16rpx;
  width: fit-content;
}

.quantity-text {
  font-size: 24rpx;
  color: #1a1a1a;
}

.arrow-icon {
  width: 24rpx;
  height: 24rpx;
}

.cart-summary {
  background-color: #ffffff;
  border-radius: 16rpx;
  padding: 24rpx;
  margin-top: 24rpx;
}

.summary-label {
  font-size: 26rpx;
  color: #666666;
  display: block;
  margin-bottom: 8rpx;
}

.summary-value {
  font-size: 26rpx;
  color: #1a1a1a;
  font-weight: 600;
  display: block;
  margin-bottom: 16rpx;
  text-align: right;
}

.summary-divider {
  height: 2rpx;
  background-color: #e0e0e0;
  margin: 16rpx 0;
}

.summary-label.total {
  font-size: 28rpx;
  font-weight: 600;
  color: #1a1a1a;
  margin-bottom: 8rpx;
}

.summary-value.total {
  font-size: 36rpx;
  font-weight: 700;
  color: #1a1a1a;
  margin-bottom: 24rpx;
}

.checkout-btn {
  background-color: #4caf50;
  padding: 24rpx;
  border-radius: 16rpx;
  text-align: center;
}

.checkout-text {
  font-size: 30rpx;
  color: #ffffff;
  font-weight: 600;
}
</style>
