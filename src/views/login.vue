<template>
    <div class="login-container">
        <div class="back-btn">
            <el-button type="text" @click="goHome">
                <el-icon><ArrowLeft /></el-icon>
                返回首页
            </el-button>
        </div>
        <el-card class="login-card" shadow="never">
            <template #header>
                <h2 class="login-title">用户登录</h2>
            </template>
            <el-form :model="formData" label-width="80px">
                <el-form-item label="用户名">
                    <el-input v-model="formData.username" placeholder="请输入用户名"></el-input>
                </el-form-item>
                <el-form-item label="密码">
                    <el-input type="password" v-model="formData.password" placeholder="请输入密码"></el-input>
                </el-form-item>
                <el-form-item>
                    <el-button type="primary" @click="handleLogin" style="width: 100%">登录</el-button>
                </el-form-item>
                <el-form-item>
                    <span>还没有账号？</span>
                    <el-button type="primary" link @click="goRegister">立即注册</el-button>
                </el-form-item>
            </el-form>
        </el-card>
    </div>
</template>

<script setup>
import { reactive } from 'vue'
import { useRouter } from 'vue-router'
import { ArrowLeft } from '@element-plus/icons-vue'

const router = useRouter()

const formData = reactive({
    username: '',
    password: ''
})

const handleLogin = () => {
    console.log('登录:', formData)
}

const goRegister = () => {
    router.push('/auth/register')
}

const goHome = () => {
    router.push('/')
}
</script>

<style scoped>
.login-container {
    width: 100%;
    display: flex;
    flex-direction: column;
    align-items: center;
    justify-content: center;
    position: relative;
}

.back-btn {
    position: absolute;
    top: 40px;
    left: 40px;
}

.login-card {
    width: 360px;
}

.login-title {
    margin: 0;
    text-align: center;
    color: #303133;
}
</style>