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
            <el-button type="success" @click="openAddDialog">新增员工</el-button>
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
        <el-table-column label="操作" width="160">
          <template #default="{ row }">
            <el-button size="small" @click="openEditDialog(row)">编辑</el-button>
            <el-button size="small" type="danger" @click="handleDelete(row)">删除</el-button>
          </template>
        </el-table-column>
      </el-table>

      <el-dialog v-model="dialogVisible" :title="dialogTitle" width="500px">
        <el-form
          ref="formRef"
          :model="employeeForm"
          :rules="rules"
          label-width="90px"
        >
          <el-form-item label="编号" prop="empId">
            <el-input v-model="employeeForm.empId" disabled />
          </el-form-item>

          <el-form-item label="姓名" prop="name">
            <el-input v-model="employeeForm.name" />
          </el-form-item>

          <el-form-item label="性别" prop="sex">
            <el-select v-model="employeeForm.sex" style="width: 100%">
              <el-option label="男" value="M" />
              <el-option label="女" value="F" />
            </el-select>
          </el-form-item>

          <el-form-item label="工资" prop="salary">
            <el-input v-model.number="employeeForm.salary" />
          </el-form-item>

          <el-form-item label="生日" prop="birthDate">
            <el-date-picker
              v-model="employeeForm.birthDate"
              type="date"
              value-format="YYYY-MM-DD"
              style="width: 100%"
            />
          </el-form-item>

          <el-form-item label="部门" prop="branchId">
            <el-select v-model="employeeForm.branchId" placeholder="请选择部门" style="width: 100%">
              <el-option
                v-for="b in branches"
                :key="b.branchId"
                :label="`${b.branchId} - ${b.branchName}`"
                :value="b.branchId"
              />
            </el-select>
          </el-form-item>

          <el-form-item label="主管编号" prop="supId">
            <el-input v-model.number="employeeForm.supId" />
          </el-form-item>
        </el-form>

        <template #footer>
          <el-button @click="dialogVisible = false">取消</el-button>
          <el-button type="primary" :loading="saving" @click="handleSave">保存</el-button>
        </template>
      </el-dialog>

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
import { ref, onMounted, nextTick } from 'vue'
import request from './api/request'
import { ElMessage, ElMessageBox } from 'element-plus'
import type { FormInstance, FormRules } from 'element-plus'

const formRef = ref<FormInstance>()

// 新增员工校验规则
const rules: FormRules = {
  empId: [
    { required: true, message: '员工编号不能为空', trigger: 'change' }
  ],
  name: [
    { required: true, message: '请输入姓名', trigger: 'blur' },
    { min: 1, max: 20, message: '姓名长度 1 到 20 个字符', trigger: 'blur' }
  ],
  sex: [
    { required: true, message: '请选择性别', trigger: 'change' }
  ],
  salary: [
    { required: true, message: '请输入工资', trigger: 'blur' },
    {
      validator: (_rule, value, callback) => {
        if (value == null || Number(value) < 0) {
          callback(new Error('工资不能小于 0'))
        } else {
          callback()
        }
      },
      trigger: 'blur'
    }
  ],
  birthDate: [
    { required: true, message: '请选择生日', trigger: 'change' }
  ],
  branchId: [
    { required: true, message: '请选择部门', trigger: 'change' }
  ]
}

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
    const res = await request.post('/user/login', loginForm.value)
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
    const res = await request.get('/employee/page', {
      params: {
        pageNum: pageNum.value,
        pageSize: pageSize.value,
        name: searchName.value || undefined
      },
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

const dialogVisible = ref(false)
const dialogTitle = ref('新增员工')
const isEdit = ref(false)
const saving = ref(false)

const employeeForm = ref({
  empId: null as number | null,
  name: '',
  sex: 'M',
  salary: 0,
  birthDate: '',
  branchId: null as number | null,
  supId: null as number | null
})

const resetForm = () => {
  employeeForm.value = {
    empId: null,
    name: '',
    sex: 'M',
    salary: 0,
    birthDate: '',
    branchId: null,
    supId: null
  }
}

const branches = ref<{ branchId: number; branchName: string }[]>([])

// 获取部门
const loadBranches = async () => {
  try {
    const res = await request.get('/branch')
    if (res.data.code === 200) {
      branches.value = res.data.data
    }
  } catch (err: any) {
    ElMessage.error(err.message || '获取部门失败')
  }
}

// 请求下一个编号
const openAddDialog = async () => {
  resetForm()
  dialogTitle.value = '新增员工'
  isEdit.value = false
  dialogVisible.value = true

  try {
    const res = await request.get('/employee/nextId')
    if (res.data.code === 200) {
      employeeForm.value.empId = res.data.data
    }
  } catch (err: any) {
    ElMessage.error(err.message || '获取编号失败')
  }

  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const openEditDialog = (row: Employee) => {
  employeeForm.value = { ...row }
  dialogTitle.value = '编辑员工'
  isEdit.value = true
  dialogVisible.value = true

  nextTick(() => {
    formRef.value?.clearValidate()
  })
}

const handleSave = async () => {
  if (!formRef.value) return

  try {
    await formRef.value.validate()
  } catch {
    return
  }

  saving.value = true
  try {
    let res
    if (isEdit.value) {
      res = await request.put('/employee', employeeForm.value)
    } else {
      res = await request.post('/employee', employeeForm.value)
    }

    if (res.data.code === 200) {
      ElMessage.success(isEdit.value ? '修改成功' : '新增成功')
      dialogVisible.value = false
      await loadEmployees()
    } else {
      ElMessage.error(res.data.msg || '保存失败')
    }
  } catch (err: any) {
    ElMessage.error(err.message || '请求失败')
  } finally {
    saving.value = false
  }
}

const handleDelete = async (row: Employee) => {
  try {
    await ElMessageBox.confirm(`确定删除员工 ${row.name} 吗？`, '提示', {
      type: 'warning'
    })
    await request.delete(`/employee/${row.empId}`)
    ElMessage.success('删除成功')
    await loadEmployees()
  } catch (err: any) {
    // 取消删除也会进 catch，这里不报错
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

onMounted(async () => {
  if (token.value) {
    await loadBranches()
    await loadEmployees()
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
