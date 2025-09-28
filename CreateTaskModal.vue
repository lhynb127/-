<!--
 * @Author: joe 847304926@qq.com
 * @Date: 2025-07-29 17:47:50
 * @LastEditors: joe 847304926@qq.com
 * @LastEditTime: 2025-08-12 17:49:53
 * @FilePath: d:\PlatForm\wind-farm-platform\frontend\src\components\CreateTaskModal.vue
 * @Description: 
 * 
 * Copyright (c) 2025 by joe, All Rights Reserved.
-->

<template>
    <div class="fixed inset-0 bg-black bg-opacity-50 flex items-center justify-center z-50" @click="closeModal">
      <div class="bg-white rounded-lg shadow-xl max-w-md w-full mx-4" @click.stop>
        <div class="p-6">
          <div class="flex justify-between items-center mb-6">
            <h3 class="text-xl font-semibold text-gray-900">创建新项目</h3>
            <button @click="$emit('close')" class="text-gray-400 hover:text-gray-600">
              <svg class="w-6 h-6" fill="none" stroke="currentColor" viewBox="0 0 24 24">
                <path stroke-linecap="round" stroke-linejoin="round" stroke-width="2" d="M6 18L18 6M6 6l12 12"></path>
              </svg>
            </button>
          </div>
  
          <form @submit.prevent="createTask">
            <!-- 项目名称 -->
            <div class="mb-4">
              <label for="taskName" class="block text-sm font-medium text-gray-700 mb-2">
                项目名称 <span class="text-red-500">*</span>
              </label>
              <input
                id="taskName"
                v-model="formData.name"
                type="text"
                required
                placeholder="例如：海上风电场A区优化"
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
                :class="{ 'border-red-300': errors.name }"
              >
              <p v-if="errors.name" class="mt-1 text-sm text-red-600">{{ errors.name }}</p>
            </div>
  
            <!-- 项目描述 -->
            <div class="mb-4">
              <label for="taskDescription" class="block text-sm font-medium text-gray-700 mb-2">
                项目描述
              </label>
              <textarea
                id="taskDescription"
                v-model="formData.description"
                rows="3"
                placeholder="描述您的风电场项目..."
                class="w-full px-3 py-2 border border-gray-300 rounded-md focus:outline-none focus:ring-2 focus:ring-blue-500 focus:border-transparent"
              ></textarea>
            </div>
  

  
            <!-- 模板说明 -->
            <div v-if="templateDescription" class="mb-6 p-3 bg-blue-50 rounded-md">
              <p class="text-sm text-blue-700">{{ templateDescription }}</p>
            </div>
  
            <!-- 按钮组 -->
            <div class="flex justify-end space-x-3">
              <button
                type="button"
                @click="$emit('close')"
                class="px-4 py-2 border border-gray-300 rounded-md text-gray-700 hover:bg-gray-50 focus:outline-none focus:ring-2 focus:ring-blue-500"
                :disabled="loading"
              >
                取消
              </button>
              <button
                type="submit"
                class="px-4 py-2 bg-blue-600 text-white rounded-md hover:bg-blue-700 focus:outline-none focus:ring-2 focus:ring-blue-500 disabled:bg-blue-400"
                :disabled="loading || !isFormValid"
              >
                <span v-if="loading" class="flex items-center">
                  <div class="animate-spin rounded-full h-4 w-4 border-b-2 border-white mr-2"></div>
                  创建中...
                </span>
                <span v-else>创建项目</span>
              </button>
            </div>
          </form>
        </div>
      </div>
    </div>
  </template>
  
  <script setup>
  import { ref, computed, reactive } from 'vue'
  import { useTaskManager } from '../composables/useTaskManager.js'
  
  const emit = defineEmits(['close', 'created'])
  
  const { createTask: createNewTask } = useTaskManager()
  
  // 表单数据
  const formData = reactive({
    name: '',
    description: '',
    type: 'onshore',
    useTemplate: 'none'
  })
  
  // 状态
  const loading = ref(false)
  const errors = reactive({
    name: ''
  })
  
  // 计算属性
  const isFormValid = computed(() => {
    return formData.name.trim().length >= 2
  })
  

  
  // 方法
  const validateForm = () => {
    errors.name = ''
    
    if (!formData.name.trim()) {
      errors.name = '项目名称不能为空'
      return false
    }
    
    if (formData.name.trim().length < 2) {
      errors.name = '项目名称至少需要2个字符'
      return false
    }
    
    if (formData.name.trim().length > 50) {
      errors.name = '项目名称不能超过50个字符'
      return false
    }
    
    return true
  }
  
  const createTask = async () => {
    if (!validateForm()) {
      return
    }
    
    loading.value = true
    
    try {
      const taskData = {
        name: formData.name.trim(),
        description: formData.description.trim(),
        type: formData.type,
        useTemplate: formData.useTemplate
      }
      
      const newTask = await createNewTask(taskData)
      emit('created', newTask)
      
    } catch (error) {
      console.error('创建项目失败:', error)
      alert('创建项目失败: ' + error.message)
    } finally {
      loading.value = false
    }
  }
  
  const closeModal = () => {
    if (!loading.value) {
      emit('close')
    }
  }
  </script>