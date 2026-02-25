<script setup lang="ts">

import TodoItem from './TodoItem.vue';
import type { Todo } from '@/types';


defineProps<{
    todos: Todo[]
    deleteTodoById: (id: number) => void
    changeCompleteTodos: (id: number) => void
}>()

</script>


<template>

<TodoItem
v-for="todo in todos"
:key="todo.id"
:todo="todo"
:deleteTodoById="deleteTodoById"
:changeCompleteTodos="changeCompleteTodos"/>

</template>