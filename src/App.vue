<script setup lang="ts">
import { computed, reactive, ref, watch } from 'vue'

interface PolicyData {
  policyNo: string;
  productName: string;
  status: string;
}

const searchForm = reactive({
  policyNo: ''
})
const loading = ref(false)
const isSearched = ref(false)
const result = ref<PolicyData[]>([])
const errorMessage = ref('')

const formattedPolicyNo = computed(() => {
  if (result.value.length > 0) {
    return ''
  }
  const raw = searchForm.policyNo.trim().toUpperCase()
  return raw ? `COMPUTED格式化結果：[${raw}]` : '尚未輸入號碼'
  })

watch(
  () => searchForm.policyNo,
  () => {
    errorMessage.value = ''
    isSearched.value = false
  }
)

async function submit() {
  const targetNo = searchForm.policyNo.trim().toUpperCase()

  if (!targetNo) {
    errorMessage.value = '保單不得為空!'
    return
  }
  loading.value = true
  errorMessage.value = ''
  result.value = []

  try {
    await new Promise((resolve) => setTimeout(resolve, 1000))

    const mockDatabase: PolicyData[] = [
      { policyNo: 'A001', productName: '海外旅平險', status: '有效' },
      { policyNo: 'A002', productName: '儲蓄型保險', status: '有效' },
      { policyNo: 'B001', productName: '實支實付醫療險', status: '停效' }
    ]

    const matchedData = mockDatabase.filter(item => item.policyNo === targetNo)
    result.value = matchedData
    isSearched.value = true
  } catch (error) {
    errorMessage.value = '查詢失敗'
  } finally {
    loading.value = false
  }
}
</script>

<template>
  <div>
    <h2>📋 保單摘要查詢系統</h2>
    <input v-model="searchForm.policyNo" placeholder="請輸入保單號" />
    <button @click="submit">查詢</button>
    <p>
      {{ formattedPolicyNo }}
    </p>
    <p v-if="loading">⏳ 查詢中...</p>
    <p v-else-if="errorMessage">❌ 錯誤：{{ errorMessage }}</p>
    <ul v-else-if="result.length">
      <li v-for="item in result" :key="item.productName">
        <strong>【{{ item.productName }}】</strong>
        <p>保單號碼：{{ item.policyNo }}</p>
        <p>狀態：<span :style="{ color: item.status === '有效' ? 'green' : 'red' }">{{ item.status }}</span></p>
      </li>
    </ul>
    <p v-else-if="isSearched">查無資料</p>
  </div>
</template>