<script setup lang="ts">
await new Promise(resolve => setTimeout(resolve, 1000))
</script>

<template>
  <div>
    1秒後にローディング(SSR)が完了します。
  </div>
</template>