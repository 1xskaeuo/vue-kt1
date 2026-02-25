<script setup lang="ts">
import type { Todo } from '@/types';


    defineProps<{
        todo: Todo
        deleteTodoById: (id:number) => void
        changeCompleteTodos: (id: number) => void
    }>()

</script>

<template>

    <div
    class="todo-card"
    :style="{backgroundColor: todo.completed ? 'green' : 'red'}"
    @dblclick="deleteTodoById(todo.id)"
    @click="changeCompleteTodos(todo.id)">
        <h2>{{ todo.title }}</h2>
    </div>

</template>