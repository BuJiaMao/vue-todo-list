<template>
  <!-- 整个待办清单容器 -->
  <div class="todo-container">
    <h1>我的待办清单</h1>
    
    <!-- 1. 添加待办的输入框 + 按钮 -->
    <div class="todo-add">
      <input v-model="inputText"  placeholder="请输入待办事项，按回车添加" @keyup.enter="addTodo"  class="todo-input"/>
      <button @click="addTodo" class="add-btn">添加</button>
    </div>

    <!-- 2. 待办列表 -->
    <div class="todo-list" v-if="todoList.length > 0">
      <div class="todo-item" 
        v-for="(todo, index) in todoList"  
        :key="index" 
        :class="{ completed: todo.done }"  
      >
        <!-- 复选框：绑定完成状态 -->
        <input 
          type="checkbox" 
          v-model="todo.done" 
          class="todo-checkbox"
        >
        <!-- 待办文本 -->
        <span class="todo-text">{{ todo.text }}</span>
        <!-- 删除按钮 -->
        <button @click="deleteTodo(index)" class="del-btn">删除</button>
      </div>
    </div>

    <!-- 空列表提示 -->
    <div class="empty-tip" v-else>暂无待办事项，赶紧添加吧！</div>

    <!-- 3. 底部操作按钮 -->
    <div class="todo-footer" v-if="todoList.length > 0">
      <button @click="clearAll" class="clear-btn">清空所有</button>
      <span class="count">已完成：{{ completedCount }} / 总数：{{ todoList.length }}</span>
    </div>
  </div>
</template>

<script>
export default {
  name: 'TodoList',
  // 数据定义
  data() {
    return {
      inputText: '',  // 输入框的内容
      todoList: []    // 待办列表（数组，每个元素是对象：{text: '内容', done: false}）
    }
  },
  // 页面加载时执行：从本地存储读取数据
  mounted() {
    const savedTodos = localStorage.getItem('vue-todo-list')
    if (savedTodos) {
      this.todoList = JSON.parse(savedTodos)
    }
  },
  // 计算属性：统计已完成的待办数量
  computed: {
    completedCount() {
      // 过滤出done为true的项，返回数量
      return this.todoList.filter(todo => todo.done).length
    }
  },
  // 方法定义（所有操作逻辑）
  methods: {
    // 1. 添加待办
    addTodo() {
      // 去除首尾空格，避免空内容
      const text = this.inputText.trim()
      if (!text) {
        alert('请输入待办事项！')
        return
      }
      // 把新待办添加到列表
      this.todoList.push({
        text: text,
        done: false  // 默认未完成
      })
      // 清空输入框
      this.inputText = ''
      // 保存到本地存储
      this.saveToLocalStorage()
    },

    // 2. 删除单个待办
    deleteTodo(index) {
      if (confirm('确定要删除吗？')) {
        this.todoList.splice(index, 1)  // 删除数组中指定索引的项
        this.saveToLocalStorage()
      }
    },

    // 3. 清空所有待办
    clearAll() {
      if (confirm('确定清空所有待办吗？')) {
        this.todoList = []
        this.saveToLocalStorage()
      }
    },

    // 4. 保存数据到本地存储（封装成方法，方便复用）
    saveToLocalStorage() {
      localStorage.setItem('vue-todo-list', JSON.stringify(this.todoList))
    }
  }
}
</script>

<!-- 样式部分：让页面更美观 -->
<style scoped>
/* 全局容器 */
.todo-container {
  width: 500px;
  margin: 50px auto;
  padding: 20px;
  border: 1px solid #eee;
  border-radius: 8px;
  box-shadow: 0 0 10px rgba(0,0,0,0.1);
}

h1 {
  text-align: center;
  color: #333;
}

/* 添加待办区域 */
.todo-add {
  display: flex;
  gap: 10px;
  margin-bottom: 20px;
}

.todo-input {
  flex: 1;
  padding: 8px 12px;
  border: 1px solid #ddd;
  border-radius: 4px;
  font-size: 16px;
}

.add-btn {
  padding: 8px 20px;
  background: #42b983;  /* Vue 主题绿 */
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

/* 待办列表 */
.todo-list {
  margin: 10px 0;
}

.todo-item {
  display: flex;
  align-items: center;
  padding: 10px;
  border-bottom: 1px solid #eee;
  gap: 10px;
}

/* 已完成的样式 */
.completed .todo-text {
  color: #999;
  text-decoration: line-through;
}

.todo-checkbox {
  width: 18px;
  height: 18px;
  cursor: pointer;
}

.todo-text {
  flex: 1;
  font-size: 16px;
}

.del-btn {
  padding: 4px 8px;
  background: #ff4444;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

/* 空提示 */
.empty-tip {
  text-align: center;
  color: #999;
  padding: 20px;
}

/* 底部操作 */
.todo-footer {
  display: flex;
  justify-content: space-between;
  align-items: center;
  margin-top: 20px;
  padding-top: 10px;
  border-top: 1px solid #eee;
}

.clear-btn {
  padding: 6px 12px;
  background: #666;
  color: white;
  border: none;
  border-radius: 4px;
  cursor: pointer;
}

.count {
  color: #666;
}
</style>
