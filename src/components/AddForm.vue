<template>
  <div class="input_elem">
    <input @keyup="handleKeyUp" />
  </div>
</template>

<script setup lang="ts">
const props = defineProps<{
  addTodo: (title: string) => void
}>()

function handleKeyUp(event: KeyboardEvent): void {
  const input = event.target as HTMLInputElement
  if (event.key === 'Enter' && input.value.trim()) {
    props.addTodo(input.value)
    input.value = ''
  }
}
</script>