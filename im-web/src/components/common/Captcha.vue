<template>
  <div class="captcha-container">
    <div class="captcha-input-group">
      <el-input
        v-model="inputCode"
        placeholder="请输入验证码"
        :maxlength="4"
        @input="handleInput"
        @blur="validateCaptcha"
        style="width: 120px;"
      />
      <canvas
        ref="captchaCanvas"
        :width="canvasWidth"
        :height="canvasHeight"
        @click="refreshCaptcha"
        class="captcha-canvas"
        title="点击刷新验证码"
      ></canvas>
      <el-button
        size="small"
        icon="el-icon-refresh"
        @click="refreshCaptcha"
        title="刷新验证码"
      ></el-button>
    </div>
    <div v-if="errorMessage" class="error-message">{{ errorMessage }}</div>
  </div>
</template>

<script>
export default {
  name: 'Captcha',
  props: {
    width: {
      type: Number,
      default: 120
    },
    height: {
      type: Number,
      default: 40
    },
    length: {
      type: Number,
      default: 4
    }
  },
  data() {
    return {
      inputCode: '',
      captchaCode: '',
      canvasWidth: this.width,
      canvasHeight: this.height,
      errorMessage: ''
    }
  },
  mounted() {
    this.generateCaptcha()
  },
  methods: {
    // 生成随机验证码
    generateRandomCode() {
      const chars = 'ABCDEFGHJKLMNPQRSTUVWXYZabcdefhijkmnpqrstuvwxyz23456789'
      let result = ''
      for (let i = 0; i < this.length; i++) {
        result += chars.charAt(Math.floor(Math.random() * chars.length))
      }
      return result
    },

    // 生成验证码并绘制到canvas
    generateCaptcha() {
      this.captchaCode = this.generateRandomCode()
      this.drawCaptcha()
    },

    // 绘制验证码
    drawCaptcha() {
      const canvas = this.$refs.captchaCanvas
      const ctx = canvas.getContext('2d')
      
      // 清除画布
      ctx.clearRect(0, 0, this.canvasWidth, this.canvasHeight)
      
      // 设置背景
      const gradient = ctx.createLinearGradient(0, 0, this.canvasWidth, this.canvasHeight)
      gradient.addColorStop(0, '#f0f0f0')
      gradient.addColorStop(1, '#e0e0e0')
      ctx.fillStyle = gradient
      ctx.fillRect(0, 0, this.canvasWidth, this.canvasHeight)
      
      // 绘制干扰线
      for (let i = 0; i < 5; i++) {
        ctx.strokeStyle = this.getRandomColor()
        ctx.lineWidth = Math.random() * 2
        ctx.beginPath()
        ctx.moveTo(Math.random() * this.canvasWidth, Math.random() * this.canvasHeight)
        ctx.lineTo(Math.random() * this.canvasWidth, Math.random() * this.canvasHeight)
        ctx.stroke()
      }
      
      // 绘制验证码文字
      for (let i = 0; i < this.captchaCode.length; i++) {
        const char = this.captchaCode[i]
        const x = (this.canvasWidth / this.length) * i + 10
        const y = this.canvasHeight / 2 + 5
        
        ctx.font = `${18 + Math.random() * 8}px Arial`
        ctx.fillStyle = this.getRandomColor()
        ctx.textBaseline = 'middle'
        
        // 随机旋转角度
        const angle = (Math.random() - 0.5) * 0.4
        ctx.save()
        ctx.translate(x, y)
        ctx.rotate(angle)
        ctx.fillText(char, 0, 0)
        ctx.restore()
      }
      
      // 绘制干扰点
      for (let i = 0; i < 50; i++) {
        ctx.fillStyle = this.getRandomColor()
        ctx.beginPath()
        ctx.arc(Math.random() * this.canvasWidth, Math.random() * this.canvasHeight, Math.random() * 2, 0, 2 * Math.PI)
        ctx.fill()
      }
    },

    // 获取随机颜色
    getRandomColor() {
      const r = Math.floor(Math.random() * 256)
      const g = Math.floor(Math.random() * 256)
      const b = Math.floor(Math.random() * 256)
      return `rgb(${r},${g},${b})`
    },

    // 刷新验证码
    refreshCaptcha() {
      this.generateCaptcha()
      this.inputCode = ''
      this.errorMessage = ''
      this.$emit('refresh')
    },

    // 处理输入
    handleInput(value) {
      this.inputCode = value.toUpperCase()
      this.errorMessage = ''
      this.$emit('input', this.inputCode)
    },

    // 验证验证码
    validateCaptcha() {
      const isValid = this.inputCode.toUpperCase() === this.captchaCode.toUpperCase()
      if (this.inputCode && !isValid) {
        this.errorMessage = '验证码错误'
      } else {
        this.errorMessage = ''
      }
      this.$emit('validate', {
        isValid,
        code: this.inputCode
      })
      return isValid
    },

    // 重置验证码
    reset() {
      this.inputCode = ''
      this.errorMessage = ''
      this.refreshCaptcha()
    },

    // 获取验证结果
    getValidationResult() {
      return this.validateCaptcha()
    }
  }
}
</script>

<style scoped lang="scss">
.captcha-container {
  .captcha-input-group {
    display: flex;
    align-items: center;
    gap: 8px;
    
    .captcha-canvas {
      border: 1px solid #dcdfe6;
      border-radius: 4px;
      cursor: pointer;
      transition: border-color 0.2s;
      
      &:hover {
        border-color: #409eff;
      }
    }
  }
  
  .error-message {
    color: #f56c6c;
    font-size: 12px;
    margin-top: 4px;
    line-height: 1;
  }
}
</style>