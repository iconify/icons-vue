<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="d1ae5kbut"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="coolicons:dress-fill-sharp" /></template>
<style>
.d1ae5kbut {
  fill: currentColor;
  d: path("M15.986 2H16a1 1 0 0 1 .981.804l1 5a1 1 0 0 1-.087.643L16.618 11H7.382L6.106 8.447a1 1 0 0 1-.087-.643l1-5A1 1 0 0 1 9 3c0 .796.316 1.559.879 2.121A3 3 0 0 0 15 3a1 1 0 0 1 .986-1m4.888 18.514A1 1 0 0 1 20 22H4a1 1 0 0 1-.874-1.486L7.3 13h9.4Z");
}

</style>
