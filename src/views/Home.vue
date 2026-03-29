<template>
  <div>
    <h1>欢迎登录系统!</h1>
    <button @click="logout">退出登录</button>
  </div>
</template>

<script setup>
import { useRouter } from 'vue-router'

const router = useRouter()

const logout = () => {
  localStorage.removeItem('username')
  localStorage.removeItem('password')
  alert('已退出登录')
  router.push('/login')
}
</script>