<template>
  <view class="game-start-container">
    <!-- 背景装饰元素 -->
    <view class="decoration circle-1"></view>
    <view class="decoration circle-2"></view>
    <view class="hexagon-bg"></view>
    
    <view class="medical-icons">
      <view class="medical-icon icon-1">⚕</view>
      <view class="medical-icon icon-2">💊</view>
      <view class="medical-icon icon-3">🧬</view>
      <view class="medical-icon icon-4">🩺</view>
      <view class="medical-icon icon-5">🔬</view>
    </view>
    
    <!-- 内容区域 -->
    <view class="content-wrapper">
      <!-- 标题区域 -->
      <view class="brand-area">
        <view class="logo">
          <text class="logo-icon">猜</text>
        </view>
        <text class="app-name">Dr.Me</text>
        <text class="app-slogan">医学探索·游戏体验</text>
      </view>
      
      <!-- 按钮区域 -->
      <view class="button-area">
        <button class="primary-btn start-btn" @tap="startGame">
          开始游戏
        </button>
        
        <button class="secondary-btn history-btn" @tap="viewHistory">
          问诊历史
        </button>
      </view>
    </view>
    
    <!-- 底部区域 -->
    <view class="bottom-area">
      <text class="version-text">v1.0.0</text>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      title: 'Dr.Me',
    }
  },
  onLoad() {
    // 检查用户是否已登录
    this.checkLoginStatus();
  },
  methods: {
    // 检查登录状态
    checkLoginStatus() {
      const isLogin = uni.getStorageSync('isLogin');
      if (!isLogin) {
        // 未登录，跳转到登录页
        uni.navigateTo({
          url: '/pages/login/login'
        });
      }
    },
    
    // 开始游戏
    startGame() {
      uni.navigateTo({
        url: '/pages/select-major/select-major'
      });
    },
    
    // 查看问诊历史
    viewHistory() {
      uni.navigateTo({
        url: '/pages/history/history'
      });
    }
  }
}
</script>

<style>
/* 整体容器 */
.game-start-container {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  height: 100vh;
  background: linear-gradient(180deg, #E0EAFC 0%, #F4F9FF 100%);
  overflow: hidden;
  padding: 50rpx 30rpx 40rpx;
}

/* 背景装饰 */
.hexagon-bg {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  z-index: 0;
  opacity: 0.1;
  background-image: url("data:image/svg+xml,%3Csvg width='60' height='60' viewBox='0 0 60 60' xmlns='http://www.w3.org/2000/svg'%3E%3Cpath d='M0 30 L15 0 L45 0 L60 30 L45 60 L15 60 Z' fill='none' stroke='%234F6EF7' stroke-width='1'/%3E%3C/svg%3E");
  background-size: 60px 60px;
}

.decoration {
  position: absolute;
  z-index: 0;
}

.circle-1 {
  width: 300rpx;
  height: 300rpx;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(79, 110, 247, 0.1) 0%, rgba(79, 110, 247, 0) 70%);
  top: -100rpx;
  right: -100rpx;
}

.circle-2 {
  width: 400rpx;
  height: 400rpx;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(30, 136, 229, 0.1) 0%, rgba(30, 136, 229, 0) 70%);
  bottom: -200rpx;
  left: -100rpx;
}

/* 医学图标背景 */
.medical-icons {
  position: absolute;
  width: 100%;
  height: 100%;
  top: 0;
  left: 0;
  z-index: 0;
  opacity: 0.1;
}

.medical-icon {
  position: absolute;
  color: #4F6EF7;
  font-size: 40rpx;
}

.icon-1 { top: 15%; left: 10%; }
.icon-2 { top: 25%; left: 85%; }
.icon-3 { top: 60%; left: 15%; }
.icon-4 { top: 75%; left: 80%; }
.icon-5 { top: 40%; left: 50%; }

/* 内容区域 */
.content-wrapper {
  position: relative;
  z-index: 1;
  width: 100%;
  max-width: 600rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: center;
  border-radius: 30rpx;
  padding: 60rpx 40rpx;
  background-color: rgba(255, 255, 255, 0.7);
  box-shadow: 0 20rpx 60rpx rgba(79, 110, 247, 0.2);
  border: 2rpx solid rgba(255, 255, 255, 0.8);
}

/* 品牌区域 */
.brand-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 60rpx;
  z-index: 1;
}

.logo {
  width: 180rpx;
  height: 180rpx;
  background: linear-gradient(135deg, #4F6EF7 0%, #1E88E5 100%);
  border-radius: 50%;
  display: flex;
  align-items: center;
  justify-content: center;
  margin-bottom: 32rpx;
  box-shadow: 0 0 40rpx rgba(79, 110, 247, 0.3);
  position: relative;
  border: 6rpx solid rgba(255, 255, 255, 0.8);
}

.logo::before {
  content: '';
  position: absolute;
  width: 110%;
  height: 110%;
  border-radius: 50%;
  border: 4rpx dashed rgba(79, 110, 247, 0.3);
  animation: rotate 10s linear infinite;
}

@keyframes rotate {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}

.logo-icon {
  font-size: 80rpx;
  color: white;
  text-shadow: 0 4rpx 8rpx rgba(0, 0, 0, 0.2);
  position: relative;
}

.logo-icon::after {
  content: '+';
  position: absolute;
  font-size: 48rpx;
  top: -20rpx;
  right: -30rpx;
  color: #FF6B6B;
}

.app-name {
  font-size: 56rpx;
  font-weight: 700;
  margin-bottom: 16rpx;
  color: #2C3E50;
  text-shadow: 0 4rpx 8rpx rgba(0, 0, 0, 0.1);
  letter-spacing: 2rpx;
}

.app-slogan {
  font-size: 28rpx;
  color: #4F6EF7;
  text-align: center;
  text-transform: uppercase;
  letter-spacing: 4rpx;
}

/* 按钮区域 */
.button-area {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  z-index: 1;
}

.primary-btn {
  width: 100%;
  height: 110rpx;
  background: linear-gradient(90deg, #4F6EF7 0%, #1E88E5 100%);
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: white;
  font-size: 32rpx;
  font-weight: 600;
  margin-bottom: 32rpx;
  box-shadow: 0 12rpx 24rpx rgba(79, 110, 247, 0.2);
  cursor: pointer;
  transition: all 0.3s ease;
  position: relative;
  overflow: hidden;
  border: 2rpx solid rgba(255, 255, 255, 0.5);
}

.primary-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: 0.5s;
}

.primary-btn:active::before {
  left: 100%;
}

.primary-btn:active {
  transform: translateY(-4rpx);
  box-shadow: 0 16rpx 32rpx rgba(79, 110, 247, 0.3);
}

.secondary-btn {
  width: 100%;
  height: 110rpx;
  background: rgba(255, 255, 255, 0.8);
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #4F6EF7;
  font-size: 32rpx;
  font-weight: 600;
  box-shadow: 0 12rpx 24rpx rgba(0, 0, 0, 0.1);
  cursor: pointer;
  transition: all 0.3s ease;
  border: 2rpx solid rgba(79, 110, 247, 0.3);
}

.secondary-btn:active {
  transform: translateY(-4rpx);
  box-shadow: 0 16rpx 32rpx rgba(0, 0, 0, 0.15);
}

/* 底部区域 */
.bottom-area {
  width: 100%;
  text-align: center;
  z-index: 1;
  margin-top: 60rpx;
}

.version-text {
  font-size: 24rpx;
  color: #95A5A6;
  position: relative;
}

.version-text::before, .version-text::after {
  content: '•';
  margin: 0 16rpx;
  color: #4F6EF7;
}
</style>
