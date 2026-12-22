<template>
    <div class="main">
        <Header/>
        <TaskList/>        
    </div>
</template>

<script setup>
import Header from './Header.vue';
import TaskList from './TaskList.vue';

</script>

<style lang="scss" scoped>
    .main {
        max-width: 1440px;
        margin: 0 auto;
    }
</style>