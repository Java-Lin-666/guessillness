<template>
  <view class="login-container">
    <!-- 背景装饰元素 -->
    <view class="decoration circle-1"></view>
    <view class="decoration circle-2"></view>
    <view class="hexagon-bg"></view>
    
    <!-- 医学图标背景 -->
    <view class="medical-icons">
      <text class="medical-icon icon-1">⚕</text>
      <text class="medical-icon icon-2">💊</text>
      <text class="medical-icon icon-3">🧬</text>
      <text class="medical-icon icon-4">🩺</text>
      <text class="medical-icon icon-5">🔬</text>
    </view>
    
    <view class="login-content">
      <!-- 品牌区域 -->
      <view class="brand-area">
        <view class="logo">
          <text class="logo-icon">猜</text>
        </view>
        <view class="app-name">猜病大师</view>
        <view class="app-slogan">医学探索·游戏体验</view>
      </view>
      
      <!-- 登录区域 -->
      <view class="login-area">
        <view class="welcome-text">开始你的诊断冒险</view>
        
        <!-- 游戏统计数据 -->
        <view class="game-stats">
          <view class="stat-item">
            <view class="stat-value">0</view>
            <view class="stat-label">诊断次数</view>
          </view>
          <view class="stat-item">
            <view class="stat-value">新手</view>
            <view class="stat-label">医师等级</view>
          </view>
          <view class="stat-item">
            <view class="stat-value">0</view>
            <view class="stat-label">经验值</view>
          </view>
        </view>
        
        <!-- 健康条 -->
        <view class="health-bar">
          <view class="health-bar-fill"></view>
        </view>
        
        <!-- 微信登录按钮 -->
        <button class="wechat-btn" open-type="getUserInfo" @getuserinfo="getUserInfo">
          <text class="wechat-icon">
            <text class="iconfont icon-wechat"></text>
          </text>
          微信一键登录
        </button>
        
        <view class="privacy-text">
          登录即表示您同意<text class="privacy-link" @tap="openPrivacy('user')">《用户协议》</text>和<text class="privacy-link" @tap="openPrivacy('privacy')">《隐私政策》</text>
        </view>
      </view>
      
      <!-- 底部区域 -->
      <view class="bottom-area">
        <text class="version-text">v1.0.0</text>
      </view>
    </view>
  </view>
</template>

<script>
export default {
  data() {
    return {
      title: '猜病大师',
    }
  },
  onLoad() {
    // 检查用户是否已登录
    this.checkLoginStatus();
    
    // 获取微信环境信息
    this.getSystemInfo();
  },
  methods: {
    // 获取用户信息
    getUserInfo(e) {
      if (e.detail.userInfo) {
        // 用户同意授权
        console.log('用户信息:', e.detail.userInfo);
        
        // 调用微信登录
        this.wxLogin();
      } else {
        // 用户拒绝授权
        uni.showToast({
          title: '您拒绝了授权，无法使用该功能',
          icon: 'none'
        });
      }
    },
    
    // 微信登录
    wxLogin() {
      uni.showLoading({
        title: '登录中...'
      });
      
      // 调用微信登录接口
      uni.login({
        provider: 'weixin',
        success: (loginRes) => {
          console.log('微信登录成功:', loginRes);
          
          // 获取到code后，可以发送给后端换取用户信息
          const code = loginRes.code;
          
          // TODO: 这里需要调用后端接口，传入code获取用户信息
          // 模拟登录成功
          setTimeout(() => {
            uni.hideLoading();
            uni.showToast({
              title: '登录成功',
              icon: 'success'
            });
            
            // 存储登录状态
            uni.setStorageSync('isLogin', true);
            
            // 跳转到首页或其他页面
            // uni.switchTab({
            //   url: '/pages/home/home'
            // });
          }, 1000);
        },
        fail: (err) => {
          console.error('微信登录失败:', err);
          uni.hideLoading();
          uni.showToast({
            title: '登录失败，请重试',
            icon: 'none'
          });
        }
      });
    },
    
    // 检查登录状态
    checkLoginStatus() {
      const isLogin = uni.getStorageSync('isLogin');
      if (isLogin) {
        // 已登录，可以跳转到首页
        // uni.switchTab({
        //   url: '/pages/home/home'
        // });
      }
    },
    
    // 获取系统信息
    getSystemInfo() {
      uni.getSystemInfo({
        success: (res) => {
          console.log('系统信息:', res);
          // 可以根据不同平台做适配
        }
      });
    },
    
    // 打开隐私协议
    openPrivacy(type) {
      const title = type === 'user' ? '用户协议' : '隐私政策';
      // 跳转到协议页面
      // uni.navigateTo({
      //   url: `/pages/privacy/privacy?type=${type}&title=${title}`
      // });
      
      // 暂时使用提示
      uni.showToast({
        title: `查看${title}`,
        icon: 'none'
      });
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
  width: 150px;
  height: 150px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(79, 110, 247, 0.1) 0%, rgba(79, 110, 247, 0) 70%);
  top: -50px;
  right: -50px;
}

.circle-2 {
  width: 200px;
  height: 200px;
  border-radius: 50%;
  background: radial-gradient(circle, rgba(30, 136, 229, 0.1) 0%, rgba(30, 136, 229, 0) 70%);
  bottom: -100px;
  left: -50px;
}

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

/* 登录内容 */
.login-content {
  position: relative;
  display: flex;
  flex-direction: column;
  align-items: center;
  justify-content: space-between;
  width: 100%;
  height: 100%;
  padding: 100rpx 60rpx 80rpx;
  box-sizing: border-box;
  z-index: 1;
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

/* 登录区域 */
.login-area {
  width: 100%;
  display: flex;
  flex-direction: column;
  align-items: center;
}

.welcome-text {
  font-size: 48rpx;
  font-weight: 700;
  margin-bottom: 24rpx;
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

/* 游戏统计数据 */
.game-stats {
  display: flex;
  width: 80%;
  justify-content: space-between;
  margin-bottom: 40rpx;
  margin-top: 20rpx;
  font-size: 24rpx;
  color: #7F8C8D;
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
}

/* 健康条 */
.health-bar {
  width: 80%;
  height: 16rpx;
  background-color: rgba(236, 240, 241, 0.8);
  border-radius: 8rpx;
  margin: 0 auto 32rpx;
  overflow: hidden;
  border: 2rpx solid rgba(79, 110, 247, 0.2);
}

.health-bar-fill {
  height: 100%;
  width: 75%;
  background: linear-gradient(90deg, #FF6B6B 0%, #FFA07A 100%);
  border-radius: 6rpx;
}

/* 微信登录按钮 */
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

.wechat-icon {
  margin-right: 16rpx;
  font-size: 40rpx;
}

/* 隐私政策文本 */
.privacy-text {
  font-size: 24rpx;
  color: #7F8C8D;
  text-align: center;
  line-height: 1.6;
}

.privacy-link {
  color: #4F6EF7;
  text-decoration: none;
}

/* 底部区域 */
.bottom-area {
  width: 100%;
  text-align: center;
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
