<template>
    <div class="tdContainer">
        <ul class="tdList">
            <li class="tdItem" v-for="item in todos" :key="item.id">
                <div class="tdItem-main">
                    <input type="checkbox" v-model="item.completed" class="toToggle" />
                    <span class="tdTxt" :class="{ completed: item.completed }">
                        {{ item.txt }}
                    </span>
                    <span class="tdItem-date">
                        {{ item.date }}
                    </span>
                    <span class="priority-badge" :class="item.priority">
                        {{ getPriorityText(item.priority) }}
                    </span>
                    <span v-if="item.isTop" class="top-badge">🔝 已置顶</span>
                </div>
                <div class="tdItem-acts">
                    <a v-if="item.isTop" @click="top(item)">取消置顶</a>
                    <a v-else @click="top(item)">置顶</a>
                    <a @click="delTodo(item)">删除</a>
                </div>
            </li>
        </ul>
    </div>
</template>

<script>
export default {
    data() {
        return {

        }
    },
    props: ["todos"],
    methods: {
        delTodo(item) {
            this.$emit("delTodo", item)
        },
        top(item) {
            this.$emit("top", item);
        },
        getPriorityText(priority) {
            const priorityMap = {
                urgent: '急',
                medium: '中',
                low: '缓'
            };
            return priorityMap[priority] || '中';
        }
    }


}
</script>

<style scoped>
.tdList {
    list-style: none;
    padding: 0;
    text-align: left;
    background-color: #fff;
    border-radius: 10px;
}

.tdItem {
    padding: 10px 20px 10px 10px;
    border-bottom: 1px solid #ddd;
    cursor: pointer;
    display: flex;
    justify-content: space-between;
}

.tdItem:last-child {
    border-bottom: 0;
}

.tdToggle {
    cursor: pointer;
}

.tdTxt {
    padding-left: 10px;
}

.tdItem-date {
    font-size: 12px;
    color: #999;
    margin-left: 10px;
    margin-right: 10px;
}

.priority-badge {
    padding: 2px 8px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: bold;
    margin-left: 10px;
    transition: all 0.3s ease;
}

.priority-badge.urgent {
    background-color: #ffebee;
    color: #c62828;
    border: 1px solid #ef9a9a;
}

.priority-badge.medium {
    background-color: #fff8e1;
    color: #ef6c00;
    border: 1px solid #ffcc80;
}

.priority-badge.low {
    background-color: #e8f5e9;
    color: #2e7d32;
    border: 1px solid #a5d6a7;
}

.top-badge {
    background-color: #ff6b6b;
    color: white;
    padding: 2px 8px;
    border-radius: 12px;
    font-size: 12px;
    font-weight: bold;
    margin-left: 10px;
}

.completed {
    text-decoration: line-through;
    color: #999;
}

.tdItem-acts {
    display: none;
}

.tdItem-acts a {
    margin-left: 10px;
}

.tdItem-acts a:hover {
    color: red;
}

.tdItem:hover .tdItem-acts {
    display: block;
}
</style>