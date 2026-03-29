<template>
  <div class="login">
    <h2>登录系统</h2>
    <input v-model="username" placeholder="请输入账号" />
    <input v-model="password" placeholder="请输入密码" type="password" />
    <button @click="login">登录</button>
  </div>
</template>

<script setup>
import { ref } from 'vue'
import { useRouter } from 'vue-router'

const router = useRouter()
const username = ref('')
const password = ref('')

const login = () => {
  if (!username.value || !password.value) {
    alert('账号或密码没有输入')
    return
  }

  localStorage.setItem('username', username.value)
  localStorage.setItem('password', password.value)

  alert('登录成功')
  router.push('/home')
}
</script>

<style>
.login {
  margin-top: 100px;
  text-align: center;
}
input {
  display: block;
  margin: 10px auto;
  padding: 8px;
  width: 200px;
}
button {
  padding: 8px 20px;
}
</style>