<template>
  <div class="demo-view">
    <el-container>
      <el-header>
        <h1>验证码功能演示</h1>
      </el-header>
      <el-main>
        <el-row :gutter="40">
          <!-- 登录演示 -->
          <el-col :span="12">
            <el-card header="登录功能演示" shadow="hover">
              <el-form :model="loginForm" :rules="loginRules" ref="loginForm" label-width="80px">
                <el-form-item label="用户名" prop="userName">
                  <el-input v-model="loginForm.userName" placeholder="请输入用户名"></el-input>
                </el-form-item>
                <el-form-item label="密码" prop="password">
                  <el-input type="password" v-model="loginForm.password" placeholder="请输入密码"></el-input>
                </el-form-item>
                <el-form-item label="验证码" prop="captcha">
                  <captcha ref="loginCaptcha" @validate="handleLoginCaptchaValidate" />
                </el-form-item>
                <el-form-item>
                  <el-button type="primary" @click="handleLogin">登录</el-button>
                  <el-button @click="resetLoginForm">重置</el-button>
                </el-form-item>
              </el-form>
            </el-card>
          </el-col>
          
          <!-- 注册演示 -->
          <el-col :span="12">
            <el-card header="注册功能演示" shadow="hover">
              <el-form :model="registerForm" :rules="registerRules" ref="registerForm" label-width="80px">
                <el-form-item label="用户名" prop="userName">
                  <el-input v-model="registerForm.userName" placeholder="请输入用户名"></el-input>
                </el-form-item>
                <el-form-item label="昵称" prop="nickName">
                  <el-input v-model="registerForm.nickName" placeholder="请输入昵称"></el-input>
                </el-form-item>
                <el-form-item label="密码" prop="password">
                  <el-input type="password" v-model="registerForm.password" placeholder="请输入密码"></el-input>
                </el-form-item>
                <el-form-item label="确认密码" prop="confirmPassword">
                  <el-input type="password" v-model="registerForm.confirmPassword" placeholder="请确认密码"></el-input>
                </el-form-item>
                <el-form-item label="验证码" prop="captcha">
                  <captcha ref="registerCaptcha" @validate="handleRegisterCaptchaValidate" />
                </el-form-item>
                <el-form-item>
                  <el-button type="success" @click="handleRegister">注册</el-button>
                  <el-button @click="resetRegisterForm">重置</el-button>
                </el-form-item>
              </el-form>
            </el-card>
          </el-col>
        </el-row>
        
        <!-- 验证码组件独立演示 -->
        <el-row style="margin-top: 40px;">
          <el-col :span="24">
            <el-card header="验证码组件功能测试" shadow="hover">
              <div style="display: flex; align-items: center; gap: 20px; margin-bottom: 20px;">
                <span>验证码组件：</span>
                <captcha ref="testCaptcha" @validate="handleTestCaptchaValidate" />
                <el-tag :type="testCaptchaValid ? 'success' : 'danger'">
                  {{ testCaptchaValid ? '验证通过' : '验证失败' }}
                </el-tag>
              </div>
              <div>
                <p><strong>功能说明：</strong></p>
                <ul>
                  <li>自动生成4位随机验证码（包含数字和字母）</li>
                  <li>支持点击图片或刷新按钮重新生成验证码</li>
                  <li>输入时实时验证，大小写不敏感</li>
                  <li>包含干扰线和干扰点，提高安全性</li>
                  <li>验证失败时显示错误提示</li>
                </ul>
              </div>
            </el-card>
          </el-col>
        </el-row>
      </el-main>
    </el-container>
  </div>
</template>

<script>
import Captcha from '../components/common/Captcha.vue'

export default {
  name: 'Demo',
  components: {
    Captcha
  },
  data() {
    const validateUsername = (rule, value, callback) => {
      if (!value) {
        callback(new Error('请输入用户名'))
      } else {
        callback()
      }
    }
    
    const validatePassword = (rule, value, callback) => {
      if (!value) {
        callback(new Error('请输入密码'))
      } else {
        callback()
      }
    }
    
    const validateConfirmPassword = (rule, value, callback) => {
      if (!value) {
        callback(new Error('请确认密码'))
      } else if (value !== this.registerForm.password) {
        callback(new Error('两次密码输入不一致'))
      } else {
        callback()
      }
    }
    
    const validateCaptcha = (rule, value, callback) => {
      // 这里的验证逻辑会在具体的验证方法中处理
      callback()
    }
    
    return {
      // 登录表单
      loginForm: {
        userName: '',
        password: '',
        captcha: ''
      },
      loginCaptchaValid: false,
      loginRules: {
        userName: [{ validator: validateUsername, trigger: 'blur' }],
        password: [{ validator: validatePassword, trigger: 'blur' }],
        captcha: [{ validator: validateCaptcha, trigger: 'blur' }]
      },
      
      // 注册表单
      registerForm: {
        userName: '',
        nickName: '',
        password: '',
        confirmPassword: '',
        captcha: ''
      },
      registerCaptchaValid: false,
      registerRules: {
        userName: [{ validator: validateUsername, trigger: 'blur' }],
        nickName: [{ required: true, message: '请输入昵称', trigger: 'blur' }],
        password: [{ validator: validatePassword, trigger: 'blur' }],
        confirmPassword: [{ validator: validateConfirmPassword, trigger: 'blur' }],
        captcha: [{ validator: validateCaptcha, trigger: 'blur' }]
      },
      
      // 测试用
      testCaptchaValid: false
    }
  },
  methods: {
    // 登录验证码验证
    handleLoginCaptchaValidate(result) {
      this.loginCaptchaValid = result.isValid
      this.loginForm.captcha = result.code
    },
    
    // 注册验证码验证
    handleRegisterCaptchaValidate(result) {
      this.registerCaptchaValid = result.isValid
      this.registerForm.captcha = result.code
    },
    
    // 测试验证码验证
    handleTestCaptchaValidate(result) {
      this.testCaptchaValid = result.isValid
    },
    
    // 登录处理
    handleLogin() {
      if (!this.loginCaptchaValid) {
        this.$message.error('请输入正确的验证码')
        return
      }
      
      this.$refs.loginForm.validate((valid) => {
        if (valid) {
          this.$message.success('登录表单验证通过！验证码：' + this.loginForm.captcha)
        }
      })
    },
    
    // 注册处理
    handleRegister() {
      if (!this.registerCaptchaValid) {
        this.$message.error('请输入正确的验证码')
        return
      }
      
      this.$refs.registerForm.validate((valid) => {
        if (valid) {
          this.$message.success('注册表单验证通过！验证码：' + this.registerForm.captcha)
        }
      })
    },
    
    // 重置登录表单
    resetLoginForm() {
      this.$refs.loginForm.resetFields()
      this.$refs.loginCaptcha.reset()
      this.loginCaptchaValid = false
    },
    
    // 重置注册表单
    resetRegisterForm() {
      this.$refs.registerForm.resetFields()
      this.$refs.registerCaptcha.reset()
      this.registerCaptchaValid = false
    }
  }
}
</script>

<style scoped lang="scss">
.demo-view {
  min-height: 100vh;
  background: #f5f5f5;
  
  .el-header {
    background: #409eff;
    color: white;
    text-align: center;
    line-height: 60px;
    
    h1 {
      margin: 0;
      font-weight: normal;
    }
  }
  
  .el-main {
    padding: 40px;
  }
  
  .el-card {
    margin-bottom: 20px;
    
    /deep/ .el-card__header {
      background: #f8f9fa;
      font-weight: 600;
    }
  }
  
  ul {
    margin: 10px 0;
    padding-left: 20px;
    
    li {
      margin: 8px 0;
      line-height: 1.6;
    }
  }
}
</style>