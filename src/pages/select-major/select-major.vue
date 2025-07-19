<template>
  <view class="select-major-container">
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
      <!-- 标题区域 -->
      <view class="title-area">
        <text class="page-title">请选择您的专业</text>
      </view>
      
      <!-- 专业选择区域 -->
      <view class="major-selection">
        <view class="major-row">
          <button class="major-btn" @tap="selectMajor('内科')">
            内科
          </button>
          
          <button class="major-btn" @tap="selectMajor('外科')">
            外科
          </button>
        </view>
        
        <view class="major-row">
          <button class="major-btn" @tap="selectMajor('精神心理科')">
            精神心理科
          </button>
          
          <button class="major-btn" @tap="selectMajor('妇产科与儿科')">
            妇产科与儿科
          </button>
        </view>
        
        <button class="major-btn full-width" @tap="selectMajor('综合')">
          综合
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
      selectedMajor: ''
    }
  },
  methods: {
    // 选择专业
    selectMajor(major) {
      this.selectedMajor = major;
      
      // 保存选择的专业
      uni.setStorageSync('selectedMajor', major);
      
      // 跳转到游戏页面
      uni.navigateTo({
        url: '/pages/game/game'
      });
    }
  }
}
</script>

<style>
/* 整体容器 */
.select-major-container {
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
  max-width: 600rpx;
  display: flex;
  flex-direction: column;
  align-items: center;
}

/* 标题区域 */
.title-area {
  margin-bottom: 80rpx;
}

.page-title {
  font-size: 48rpx;
  font-weight: 700;
  color: #2C3E50;
  text-shadow: 0 4rpx 8rpx rgba(0, 0, 0, 0.1);
  position: relative;
}

.page-title::after {
  content: '';
  position: absolute;
  width: 80rpx;
  height: 6rpx;
  background: linear-gradient(90deg, transparent, #4F6EF7, transparent);
  bottom: -16rpx;
  left: 50%;
  transform: translateX(-50%);
}

/* 专业选择区域 */
.major-selection {
  width: 100%;
  display: flex;
  flex-direction: column;
  gap: 30rpx;
}

.major-row {
  display: flex;
  justify-content: space-between;
  gap: 30rpx;
  width: 100%;
}

.major-btn {
  flex: 1;
  height: 110rpx;
  background-color: rgba(255, 255, 255, 0.8);
  border-radius: 20rpx;
  display: flex;
  align-items: center;
  justify-content: center;
  color: #2C3E50;
  font-size: 32rpx;
  font-weight: 600;
  box-shadow: 0 12rpx 24rpx rgba(79, 110, 247, 0.15);
  border: 2rpx solid rgba(79, 110, 247, 0.3);
  transition: all 0.3s ease;
}

.major-btn:active {
  transform: translateY(-4rpx);
  box-shadow: 0 16rpx 32rpx rgba(79, 110, 247, 0.25);
  background: linear-gradient(90deg, #4F6EF7 0%, #1E88E5 100%);
  color: white;
}

.full-width {
  width: 100%;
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