<template>
  <div style="padding: 20px">
    <h2>登录测试</h2>
    <input v-model="username" placeholder="用户名" /> <br />
    <input v-model="password" type="password" placeholder="密码" /> <br />
    <button @click="login">登录</button>
    <pre style="white-space: pre-wrap; word-break: break-all;">{{ result }}</pre>
  </div>
</template>

<script setup lang="ts">
import {ref} from "vue";
import axios from 'axios'

const username = ref('zhangsan')
const password = ref('123456')
const result = ref('')

const login = async () => {
  try {
    const res = await axios.post('/api/user/login', {
      username: username.value,
      password: password.value
    })
    result.value = JSON.stringify(res.data)
    // 把 token 存起来
    if (res.data.code === 200) {
      localStorage.setItem('token', res.data.data.token)
    }
  } catch (err: any) {
    result.value = err.message
  }
}
</script>

<style scoped>

</style>
