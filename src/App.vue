<template>
  <div class="page">
    <!-- 未登录：登录框 -->
    <el-card v-if="!token" class="login-card" header="员工管理系统登录">
      <el-form :model="loginForm" label-width="70px">
        <el-form-item label="用户名">
          <el-input v-model="loginForm.username" placeholder="请输入用户名" />
        </el-form-item>
        <el-form-item label="密码">
          <el-input v-model="loginForm.password" type="password" placeholder="请输入密码" @keyup.enter="login" />
        </el-form-item>
        <el-form-item>
          <el-button type="primary" :loading="loading" @click="login">登录</el-button>
        </el-form-item>
      </el-form>
    </el-card>

    <!-- 已登录：员工列表 -->
    <el-card v-else class="list-card">
      <template #header>
        <div class="header">
          <span>员工列表</span>
          <div class="header-actions">
            <el-input
              v-model="searchName"
              placeholder="按姓名搜索"
              clearable
              style="width: 160px; margin-right: 10px"
              @keyup.enter="handleSearch"
            />
            <el-button type="primary" @click="handleSearch">搜索</el-button>
            <el-button type="danger" plain @click="logout">退出登录</el-button>
          </div>
        </div>
      </template>

      <el-table :data="employees" border stripe v-loading="loading">
        <el-table-column prop="empId" label="编号" width="80" />
        <el-table-column prop="name" label="姓名" width="100" />
        <el-table-column prop="sex" label="性别" width="80" />
        <el-table-column prop="salary" label="工资" width="100" />
        <el-table-column prop="birthDate" label="生日" width="130" />
        <el-table-column prop="branchId" label="部门编号" width="100" />
        <el-table-column prop="supId" label="主管编号" width="100" />
      </el-table>

      <div class="pager">
        <el-pagination
          background
          layout="total, prev, pager, next"
          :total="total"
          :page-size="pageSize"
          :current-page="pageNum"
          @current-change="handlePageChange"
        />
      </div>
    </el-card>
  </div>
</template>

<script setup lang="ts">
import { ref, onMounted } from 'vue'
import axios from 'axios'
import { ElMessage } from 'element-plus'

interface Employee {
  empId: number
  name: string
  sex: string
  salary: number
  birthDate: string
  branchId: number
  supId: number | null
}

const token = ref(localStorage.getItem('token') || '')

const loginForm = ref({
  username: 'zhangsan',
  password: '123456'
})

const loading = ref(false)
const employees = ref<Employee[]>([])
const total = ref(0)
const pageNum = ref(1)
const pageSize = ref(5)
const searchName = ref('')

// 登录
const login = async () => {
  if (!loginForm.value.username || !loginForm.value.password) {
    ElMessage.warning('请输入用户名和密码')
    return
  }
  loading.value = true
  try {
    const res = await axios.post('/api/user/login', loginForm.value)
    if (res.data.code === 200) {
      token.value = res.data.data.token
      localStorage.setItem('token', token.value)
      ElMessage.success('登录成功')
      pageNum.value = 1
      await loadEmployees()
    } else {
      ElMessage.error(res.data.msg || '登录失败')
    }
  } catch (err: any) {
    ElMessage.error(err.message || '请求失败')
  } finally {
    loading.value = false
  }
}

// 查询员工
const loadEmployees = async () => {
  loading.value = true
  try {
    const res = await axios.get('/api/employee/page', {
      params: {
        pageNum: pageNum.value,
        pageSize: pageSize.value,
        name: searchName.value || undefined
      },
      headers: {
        Authorization: `Bearer ${token.value}`
      }
    })
    if (res.data.code === 200) {
      employees.value = res.data.data.list
      total.value = res.data.data.total
    } else {
      ElMessage.error(res.data.msg || '查询失败')
    }
  } catch (err: any) {
    ElMessage.error(err.message || '请求失败')
  } finally {
    loading.value = false
  }
}

// 搜索：回到第一页
const handleSearch = () => {
  pageNum.value = 1
  loadEmployees()
}

// 翻页
const handlePageChange = (page: number) => {
  pageNum.value = page
  loadEmployees()
}

// 退出
const logout = () => {
  token.value = ''
  localStorage.removeItem('token')
  employees.value = []
  total.value = 0
}

onMounted(() => {
  if (token.value) {
    loadEmployees()
  }
})
</script>

<style scoped>
.page {
  min-height: 100vh;
  display: flex;
  justify-content: center;
  align-items: flex-start;
  padding: 40px 20px;
  box-sizing: border-box;
  background: #f5f7fa;
}

.login-card {
  width: 400px;
}

.list-card {
  width: 900px;
}

.header {
  display: flex;
  justify-content: space-between;
  align-items: center;
}

.header-actions {
  display: flex;
  align-items: center;
}

.pager {
  margin-top: 16px;
  display: flex;
  justify-content: flex-end;
}
</style>
