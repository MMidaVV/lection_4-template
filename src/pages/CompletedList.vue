<script setup>


</script>

<template>
    <h1>Ваши выполненные задачи</h1>
    <div class="tasks">
        <ul class="list">
            <li>
                <TaskComp/>
            </li>
        </ul>
    </div>
</template>

<style scoped>
    .tasks {
        display: flex;
        flex-direction: column;
        width: 100%;
    }
    
    .list {
        display: flex;
        flex-direction: column;
        gap: 20px;
        list-style-type: none;
    }
    
</style>