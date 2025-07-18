<template>
  <view class="login-container">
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
    <view class="content-area">
      <!-- 品牌区域 -->
      <view class="brand-area">
        <view class="logo">
          <text class="logo-icon">猜</text>
        </view>
        <text class="app-name">猜病大师</text>
        <text class="app-slogan">医学探索·游戏体验</text>
      </view>
      
      <!-- 欢迎区域 -->
      <view class="welcome-area">
        <text class="welcome-text">开始你的诊断冒险</text>
        
        <view class="game-stats">
          <view class="stat-item">
            <text class="stat-value">0</text>
            <text class="stat-label">诊断次数</text>
          </view>
          <view class="stat-item">
            <text class="stat-value">新手</text>
            <text class="stat-label">医师等级</text>
          </view>
          <view class="stat-item">
            <text class="stat-value">0</text>
            <text class="stat-label">经验值</text>
          </view>
        </view>
        
        <view class="health-bar">
          <view class="health-bar-fill"></view>
        </view>
      </view>
      
      <!-- 登录区域 -->
      <view class="login-area">
        <button class="wechat-btn" @tap="wechatLogin">
          <text class="wechat-icon iconfont icon-wechat"></text>
          微信一键登录
        </button>
        <text class="privacy-text">登录即表示您同意《用户协议》和《隐私政策》</text>
      </view>
    </view>
    
    <!-- 底部区域 -->
    <view class="bottom-area">
      <text class="version-text">v1.0.0</text>
    </view>
    
    <!-- 微信授权弹窗 -->
    <view class="modal" v-if="showModal">
      <view class="modal-content">
        <view class="modal-decoration modal-dec-1"></view>
        <view class="modal-decoration modal-dec-2"></view>
        <text class="modal-title">微信授权</text>
        <text class="modal-text">请确认是否授权猜病大师获取您的微信头像和昵称？</text>
        <button class="modal-btn" @tap="confirmAuth">确认授权</button>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      showModal: false
    }
  },
  methods: {
    // 微信登录
    wechatLogin() {
      this.showModal = true;
    },
    
    // 确认授权
    confirmAuth() {
      this.showModal = false;
      
      // 模拟登录过程
      uni.showLoading({
        title: '登录中...'
      });
      
      setTimeout(() => {
        uni.hideLoading();
        
        // 保存登录状态
        uni.setStorageSync('isLogin', true);
        
        // 跳转到首页
        uni.switchTab({
          url: '/pages/index/index'
        });
      }, 1500);
    }
  }
}
</script>

<style>
/* 整体容器 */
.login-container {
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
.content-area {
  position: relative;
  z-index: 1;
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* 品牌区域 */
.brand-area {
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 60rpx;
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

/* 欢迎区域 */
.welcome-area {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
  margin-bottom: 60rpx;
}

.welcome-text {
  font-size: 48rpx;
  font-weight: 700;
  margin-bottom: 40rpx;
  color: #2C3E50;
  text-shadow: 0 4rpx 8rpx rgba(0, 0, 0, 0.1);
  position: relative;
  text-align: center;
}

.welcome-text::after {
  content: '';
  position: absolute;
  width: 80rpx;
  height: 6rpx;
  background: linear-gradient(90deg, transparent, #4F6EF7, transparent);
  bottom: -16rpx;
  left: 50%;
  transform: translateX(-50%);
}

/* 游戏数据 */
.game-stats {
  display: flex;
  width: 100%;
  justify-content: space-between;
  margin-bottom: 40rpx;
}

.stat-item {
  display: flex;
  flex-direction: column;
  align-items: center;
}

.stat-value {
  font-size: 32rpx;
  font-weight: 700;
  color: #2C3E50;
  margin-bottom: 8rpx;
}

.stat-label {
  font-size: 20rpx;
  text-transform: uppercase;
  letter-spacing: 2rpx;
  color: #7F8C8D;
}

/* 健康条 */
.health-bar {
  width: 80%;
  height: 16rpx;
  background-color: rgba(236, 240, 241, 0.8);
  border-radius: 8rpx;
  overflow: hidden;
  border: 2rpx solid rgba(79, 110, 247, 0.2);
}

.health-bar-fill {
  height: 100%;
  width: 75%;
  background: linear-gradient(90deg, #FF6B6B 0%, #FFA07A 100%);
  border-radius: 6rpx;
}

/* 登录区域 */
.login-area {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.wechat-btn {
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
  position: relative;
  overflow: hidden;
  border: 2rpx solid rgba(255, 255, 255, 0.5);
}

.wechat-btn::before {
  content: '';
  position: absolute;
  top: 0;
  left: -100%;
  width: 100%;
  height: 100%;
  background: linear-gradient(90deg, transparent, rgba(255, 255, 255, 0.2), transparent);
  transition: 0.5s;
}

.wechat-btn:active::before {
  left: 100%;
}

.wechat-btn:active {
  transform: translateY(-4rpx);
  box-shadow: 0 16rpx 32rpx rgba(79, 110, 247, 0.3);
}

.wechat-icon {
  margin-right: 16rpx;
  font-size: 40rpx;
}

.privacy-text {
  font-size: 24rpx;
  color: #7F8C8D;
  text-align: center;
}

/* 底部区域 */
.bottom-area {
  width: 100%;
  text-align: center;
  z-index: 1;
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

/* 弹窗样式 */
.modal {
  position: fixed;
  top: 0;
  left: 0;
  width: 100%;
  height: 100%;
  background-color: rgba(236, 240, 241, 0.9);
  display: flex;
  align-items: center;
  justify-content: center;
  z-index: 10;
  backdrop-filter: blur(5px);
}

.modal-content {
  width: 85%;
  background-color: white;
  border-radius: 32rpx;
  padding: 48rpx;
  text-align: center;
  border: 2rpx solid rgba(79, 110, 247, 0.2);
  box-shadow: 0 20rpx 60rpx rgba(79, 110, 247, 0.2);
  position: relative;
}

.modal-content::before {
  content: '';
  position: absolute;
  top: -10rpx;
  left: -10rpx;
  right: -10rpx;
  bottom: -10rpx;
  border: 2rpx solid rgba(79, 110, 247, 0.1);
  border-radius: 40rpx;
  z-index: -1;
}

.modal-title {
  font-size: 36rpx;
  font-weight: 600;
  margin-bottom: 32rpx;
  color: #2C3E50;
  position: relative;
  display: inline-block;
}

.modal-title::after {
  content: '';
  position: absolute;
  width: 60rpx;
  height: 4rpx;
  background: linear-gradient(90deg, transparent, #4F6EF7, transparent);
  bottom: -12rpx;
  left: 50%;
  transform: translateX(-50%);
}

.modal-text {
  font-size: 28rpx;
  color: #7F8C8D;
  margin-bottom: 40rpx;
  display: block;
}

.modal-btn {
  background: linear-gradient(90deg, #4F6EF7 0%, #1E88E5 100%);
  color: white;
  border: none;
  border-radius: 40rpx;
  padding: 20rpx 60rpx;
  font-size: 28rpx;
  box-shadow: 0 8rpx 16rpx rgba(79, 110, 247, 0.2);
  transition: all 0.3s;
}

.modal-btn:active {
  transform: translateY(-4rpx);
  box-shadow: 0 12rpx 24rpx rgba(79, 110, 247, 0.3);
}

.modal-decoration {
  position: absolute;
  width: 80rpx;
  height: 80rpx;
  background-color: rgba(79, 110, 247, 0.1);
  border-radius: 16rpx;
  transform: rotate(45deg);
}

.modal-dec-1 {
  top: -20rpx;
  left: -20rpx;
}

.modal-dec-2 {
  bottom: -20rpx;
  right: -20rpx;
}
</style> 