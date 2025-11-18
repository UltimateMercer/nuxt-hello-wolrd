<script setup>
import { useRuntimeConfig } from "#app";
const config = useRuntimeConfig();
const user = config.public.user;
</script>
<template>
  <div class="container p-4 mx-auto">
    <h1 class="text-4xl font-bold">Hello {{ user }}!</h1>
  </div>
</template>
