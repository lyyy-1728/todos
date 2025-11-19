<template>
    <div class="hdContainer">
        <h1 class="hdTitle">待办事项</h1>
        <div class="input-container">
            <div class="input-with-priority">
                <input class="newTodo" autofocus placeholder="请输入您的待办事项，按下回车后即可添加" v-model.trim="newTodo"
                    @keyup.enter="addNewTodo" />
                <div class="priority-selector">
                    <label class="priority-label urgent" :class="{ active: priority === 'urgent' }">
                        <input type="radio" name="priority" value="urgent" v-model="priority" />
                        急
                    </label>
                    <label class="priority-label medium" :class="{ active: priority === 'medium' }">
                        <input type="radio" name="priority" value="medium" v-model="priority" />
                        常
                    </label>
                    <label class="priority-label low" :class="{ active: priority === 'low' }">
                        <input type="radio" name="priority" value="low" v-model="priority" />
                        缓
                    </label>
                </div>
            </div>
            <button class="add-btn" @click="addNewTodo">添加任务</button>
        </div>
        <p v-show="isShowMsg" class="hdMsg">
            最多输入{{ countLimit }}个字符!!!
        </p>
    </div>
</template>

<script>
const WORD_COUNT_LIMIT = 50;
export default {
    data() {
        return {
            newTodo: "",
            countLimit: WORD_COUNT_LIMIT,
            priority: "low"
        }
    },
    computed: {
        isShowMsg() {
            return this.newTodo.length > WORD_COUNT_LIMIT;
        }
    },
    methods: {
        addNewTodo() {
            if (this.newTodo.length == 0 || this.newTodo.length >
                WORD_COUNT_LIMIT) {
                return;
            }
            console.log("新增加的任务信息为：" + this.newTodo + "，优先级：" + this.priority);
            this.$emit('addTodo', {
                text: this.newTodo,
                priority: this.priority
            })
            this.newTodo = "";
        }
    }
}
</script>

<style scoped>
* {
    border: 0;
    box-sizing: border-box;
}

.hdContainer {
    text-align: center;
    font-size: 16px;
    width: 1000px;
}

.input-container {
    display: flex;
    align-items: stretch;
    justify-content: center;
    gap: 0;
}

.input-with-priority {
    position: relative;
    flex: 1;
    max-width: 1000px;
}

.newTodo {
    height: 65px;
    width: 100%;
    border: 2px solid transparent;
    border-right: none;
    border-radius: 10px 0 0 10px;
    padding: 0 200px 0 20px;
    font-size: 18px;
    margin: 0;
    transition: border-color 0.1s ease;
}

.priority-selector {
    position: absolute;
    right: 15px;
    top: 50%;
    transform: translateY(-50%);
    display: flex;
    background-color: white;
    border-radius: 16px;
    padding: 4px;
    box-shadow: 0 2px 4px rgba(0,0,0,0.15);
}

.priority-label {
    display: flex;
    align-items: center;
    justify-content: center;
    padding: 4px 12px;
    margin: 0 2px;
    cursor: pointer;
    font-weight: bold;
    font-size: 14px;
    border-radius: 12px;
    transition: all 0.2s ease;
    border: 1px solid transparent;
}

.priority-label input {
    display: none;
}

.priority-label.urgent {
    background-color: #ffebee;
    color: #c62828;
    border-color: #ef9a9a;
}

.priority-label.urgent.active {
    background-color: #c62828;
    color: white;
}

.priority-label.medium {
    background-color: #fff8e1;
    color: #ef6c00;
    border-color: #ffcc80;
}

.priority-label.medium.active {
    background-color: #ef6c00;
    color: white;
}

.priority-label.low {
    background-color: #e8f5e9;
    color: #2e7d32;
    border-color: #a5d6a7;
}

.priority-label.low.active {
    background-color: #2e7d32;
    color: white;
}

.hdTitle {
    color: #4e6ef2;
}

.add-btn {
    height: 65px;
    width: 150px;
    background-color: #4e6ef2;
    border: 2px solid #4e6ef2;
    border-radius: 0 10px 10px 0;
    padding: 0;
    vertical-align: top;
    font-size: 20px;
    font-weight: 500;
    color: white;
    cursor: pointer;
    transition: all 0.3s ease;
}

.add-btn:hover {
    background-color: #3a5ed1;
    border-color: #3a5ed1;
}

.newTodo:focus {
    outline: none;
    border-color: #3a5ed1;
}

input.newTodo::placeholder {
    color: #999;
    transform: skewX(-10deg);
}

.hdMsg {
    color: red;
    margin: 10px 0;
}
</style>