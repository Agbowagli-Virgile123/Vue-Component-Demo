<template>
    <button class="btn btn-danger m-2" @click="counter++">Counter = {{ counter }}</button>
</template>

<script setup>
    import { ref } from 'vue';
  
    let counter = ref(0);

</script>