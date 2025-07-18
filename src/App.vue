<script>
export default {
  onLaunch: function () {
    console.log('App Launch')
    // 检查更新
    this.checkUpdate();
  },
  onShow: function () {
    console.log('App Show')
  },
  onHide: function () {
    console.log('App Hide')
  },
  methods: {
    // 检查小程序更新
    checkUpdate() {
      // #ifdef MP-WEIXIN
      if (uni.canIUse('getUpdateManager')) {
        const updateManager = uni.getUpdateManager();
        updateManager.onCheckForUpdate(function(res) {
          if (res.hasUpdate) {
            updateManager.onUpdateReady(function() {
              uni.showModal({
                title: '更新提示',
                content: '新版本已经准备好，是否重启应用？',
                success: function(res) {
                  if (res.confirm) {
                    updateManager.applyUpdate();
                  }
                }
              });
            });
            updateManager.onUpdateFailed(function() {
              uni.showModal({
                title: '已有新版本',
                content: '新版本已经上线，请您删除当前小程序，重新搜索打开',
              });
            });
          }
        });
      }
      // #endif
    }
  }
}
</script>

<style>
/* 每个页面公共css */
page {
  font-family: "PingFang SC", "Helvetica Neue", Arial, sans-serif;
  background-color: #F4F9FF;
  color: #2C3E50;
  font-size: 28rpx;
  box-sizing: border-box;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

/* 微信图标字体 */
@font-face {
  font-family: "iconfont";
  src: url('https://at.alicdn.com/t/font_1331132_5lvbai88wkb.ttf?t=1569311680797') format('truetype');
}

.iconfont {
  font-family: "iconfont" !important;
  font-size: 32rpx;
  font-style: normal;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
}

.icon-wechat:before {
  content: "\e620";
}

/* 通用样式 */
.flex-row {
  display: flex;
  flex-direction: row;
  align-items: center;
}

.flex-column {
  display: flex;
  flex-direction: column;
}

.flex-center {
  display: flex;
  align-items: center;
  justify-content: center;
}

.text-center {
  text-align: center;
}

/* 主题色 */
.primary-color {
  color: #4F6EF7;
}

.primary-bg {
  background-color: #4F6EF7;
}

.accent-color {
  color: #FF6B6B;
}

/* 按钮样式 */
button {
  padding: 0;
  margin: 0;
  background-color: transparent;
  line-height: normal;
}

button::after {
  border: none;
}
</style>
