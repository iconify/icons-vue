<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qkb65gshq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:rollout-fill-sharp" /></template>
<style>
.qkb65gshq {
  fill: currentColor;
  d: path("m18.707 4.293l3 3a1 1 0 0 1 0 1.414l-3 3a1 1 0 0 1-1.414-1.414L18.586 9H15v5a1 1 0 0 1-1 1H9v5a1 1 0 0 1-1 1H3a1 1 0 0 1 0-2h4v-5a1 1 0 0 1 1-1h5V8a1 1 0 0 1 1-1h4.586l-1.293-1.293a1 1 0 0 1 1.414-1.414");
}

</style>
