<script setup lang="ts">
import { ref } from 'vue'
import type { Todo } from './types';
import AddForm from './components/AddForm.vue';
import TodoList from './components/TodoList.vue';

const start_todos: Todo[] =[
  {id: 1, title: 'Доделать эту работу', completed: true},
  {id: 2, title: 'Пойти с Ильей в дедлок', completed: false},
  {id: 3, title: 'Сходить в магазин', completed: false}
]

const todos = ref<Todo[]>(start_todos)

function deleteTodoById(id:number){

  todos.value = todos.value.filter(elem => elem.id !== id )

}

function changeCompleteTodos(id: number){

  todos.value = todos.value.map(todo => {
    if(todo.id === id){
        return{...todo, completed: !todo.completed}
    }
    return todo
  })

}


function addTodo(title: string){
    const newTodo : Todo = {
      id: Date.now(),
      title,
      completed:false
    } 
    todos.value = [...todos.value, newTodo]
}



</script>

<template>

  <div>

    <AddForm :addTodo="addTodo"/>
    <TodoList
    :todos="todos"
    :changeCompleteTodos="changeCompleteTodos"
    :deleteTodoById="deleteTodoById"/>

  </div>

</template>

<style scoped></style>
