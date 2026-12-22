<template>
    <div class="task-list">
        <div class="task-list_header">
            <h1>daily task list</h1>
            <button>+</button>
        </div>
        <div class="task-list_tabs">
            <div class="task-list_tabs_container">
                <p class="task-list_tabs_item">to do</p>
                <div class="task_list_tabs_separator"></div>
                <p class="task-list_tabs_item">done</p>
            </div>
        </div>
        <ul class="task-list_tasks">
            <TaskListItem/>
        </ul>
    </div>
</template>

<script setup>
import TaskListItem from './TaskListItem.vue';

</script>

<style lang="scss" scoped>

</style>