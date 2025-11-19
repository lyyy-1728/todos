<template>
  <div>
    <TodoHeader @addTodo="addTodo"></TodoHeader>
    <TodoList :todos="todoList" @delTodo="delTodo" @top="top"></TodoList>
    <TodoFooter :tabType="tabType" :count="todoList.length" @changeTabType="changeTabType" @clear="clear"></TodoFooter>
  </div>
</template>

<script>
import TodoHeader from "./components/TodoHeader.vue";
import TodoList from "./components/TodoList.vue";
import TodoFooter from "./components/TodoFooter.vue";
export default {
  data() {
    return {
      //测试数据
      todos: JSON.parse(localStorage.getItem('vue-todos') || '[]'),
      tabType: 0, //默认为显示全部任务
    };
  },
  computed: {
    todoList() {
      if (this.tabType == 0) {
        //显示全部
        return this.todos;
      }
      const tabType = this.tabType;
      return this.todos.filter(item => {
        if (tabType == 1)
          //未完成
          return !item.completed;
        return item.completed; //已完成
      });
    },
  },

  methods: {
    addTodo(todoData) {
      JSON.stringify(todoData);
      this.todos.push({
        id: new Date(),
        txt: todoData.text,
        completed: false,
        date: new Date().toLocaleString(),
        isTop: false,
        priority: todoData.priority
      });
    },
    delTodo(item) {
      this.todos = this.todos.filter(todo => todo.id != item.id);
    },
    changeTabType(type) {
      this.tabType = type;
    },
    clear() {
      if (window.confirm('确定要清除所有任务吗？')) {
        this.todos = [];
        JSON.stringify(this.todos);
      }

    },
    top(item) {
      // 从原数组中移除该项
      this.todos = this.todos.filter(todo => todo.id != item.id);

      if (item.isTop) {
        // 取消置顶：设置isTop为false，并根据id（创建时间）按顺序插入到未置顶项中的正确位置
        item.isTop = false;

        // 先将所有未置顶的项按id排序，找到当前项应插入的位置
        // 已置顶的项始终在未置顶项之前
        let insertIndex = 0;

        // 找到第一个未置顶项的起始位置
        while (insertIndex < this.todos.length && this.todos[insertIndex].isTop) {
          insertIndex++;
        }

        // 在未置顶项中，按id（创建时间）正序插入
        // 找到第一个id大于当前项id的位置
        for (let i = insertIndex; i < this.todos.length; i++) {
          if (this.todos[i].isTop) continue; // 跳过已置顶的项
          if (this.todos[i].id > item.id) {
            insertIndex = i;
            break;
          }
          if (i === this.todos.length - 1 || !this.todos[i + 1].isTop) {
            insertIndex = i + 1;
          }
        }

        this.todos.splice(insertIndex, 0, item);
      } else {
        // 置顶：设置isTop为true，并移到所有已置顶项的顶部
        item.isTop = true;

        // 找到第一个未置顶项的位置
        let insertIndex = 0;
        for (let i = 0; i < this.todos.length; i++) {
          if (!this.todos[i].isTop) {
            insertIndex = i;
            break;
          }
          insertIndex = i + 1;
        }
        this.todos.splice(insertIndex, 0, item);
      }
    }
  },
  watch: {
    todos: {
      handler(todos) {
        localStorage.setItem('vue-todos', JSON.stringify(todos));
      },
      deep: true
    }
  },
  components: {
    TodoHeader,
    TodoList,
    TodoFooter,
  },
};
</script>

<style>
html,
body {
  background-color: #f5f5f5;
}

#app {
  font-family: Avenir, Helvetica, Arial, sans-serif;
  -webkit-font-smoothing: antialiased;
  -moz-osx-font-smoothing: grayscale;
  text-align: center;
  color: #2c3e50;
  margin-top: 60px;
}

.container {
  max-width: 980px;

  min-height: 100%;
  margin: 0 auto;
}
</style>