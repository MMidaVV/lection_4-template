<script setup>

</script>

<template>
    <h1>Ваши задачи</h1>
    <div class="tasks">
        <ul class="list">
            <li >
                <TaskComp />
            </li>
        </ul>
    </div>
    <button class="createBtn" >Добавить задачу</button>
    <div class="form" >
        <label><strong>Название задачи</strong></label>
        <input class="form__input" type="text" >
        <label><strong>Описание задачи</strong></label>
        <input class="form__input" type="text" >
        <button class="form__button" >Создать задачу</button>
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

    .createBtn {
        width: 200px;
        height: 50px;
        display: flex;
        border-radius: 10px;
        background-color: blue;
        font-size: 20px;
        color: white;
        align-items: center;
        justify-content: center;
        font-weight: 600;
        font-size: 20px;
    }

    .form {
        display: flex;
        flex-direction: column;
        gap: 15px;
        width: 1200px;
        border-radius: 20px;
        border: 1px solid gray;
        padding: 50px;
    }

    .form__input {
        height: 45px;
        border-radius: 10px;
        padding: 10px;
        font-size: 17px;
        font-weight: 400;
    }

    .form__button {
        height: 50px;
        width: 200px;
        background-color: green;
        font-size: 20px;
        color: white;
        align-items: center;
        justify-content: center;
        border-radius: 10px;
        margin: auto;
        font-weight: 600;
        font-size: 20px;
    }
    
</style>