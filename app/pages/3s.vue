<script setup lang="ts">
await new Promise(resolve => setTimeout(resolve, 3000))
</script>

<template>
  <div>
    3秒後にローディング(SSR)が完了します。
  </div>
</template>