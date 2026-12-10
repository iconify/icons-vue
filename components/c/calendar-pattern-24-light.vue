<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="b13fh8bis"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:calendar-pattern-24-light" /></template>
<style>
.b13fh8bis {
  fill: currentColor;
  d: path("M17.75 3A3.25 3.25 0 0 1 21 6.25v11.5A3.25 3.25 0 0 1 17.75 21H6.25A3.25 3.25 0 0 1 3 17.75V6.25A3.25 3.25 0 0 1 6.25 3zm-.043 12H20v-2.293zm-5 0h3.586L20 11.293V9h-1.293zm-5 0h3.586l6-6h-3.586zM4 13.707V15h2.293l6-6H8.707zm0-1.414L7.293 9H4zM6.25 4A2.25 2.25 0 0 0 4 6.25V8h16V6.25A2.25 2.25 0 0 0 17.75 4z");
}

</style>
