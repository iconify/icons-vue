<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u01mipbyt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:shield-error-24-filled" /></template>
<style>
.u01mipbyt {
  fill: currentColor;
  d: path("M12.01 22H12l.005-.001zm-.4-19.89c.24-.15.54-.15.78 0c4.28 2.62 7.89 2.99 7.93 2.99c.38.04.68.36.68.75V12c0 7.24-8.42 9.86-8.78 9.97a.8.8 0 0 1-.43 0C11.43 21.86 3 19.24 3 12V5.85c0-.39.29-.71.68-.75c.04 0 3.65-.38 7.93-2.99M12 16a1 1 0 1 0 0 2a1 1 0 0 0 0-2m0-8.996a.75.75 0 0 0-.75.75v5.999l.007.101a.75.75 0 0 0 1.493-.101v-6l-.007-.1a.75.75 0 0 0-.743-.65");
}

</style>
