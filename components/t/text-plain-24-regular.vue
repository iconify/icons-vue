<script setup>
import { Icon } from '@iconify/css-vue';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pn3q4ublj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fluent:text-plain-24-regular" /></template>
<style>
.pn3q4ublj {
  fill: currentColor;
  d: path("M4.5 14h7v-3H13v4.5h1V20h-1.5v-4.5h-9V20H2v-4.5h1V11h1.5zm16-3H22v9h-1.5v-1h-1v1h-3v-1H15v-4.5h1.5v-1h4v-2h-4v1H15V11h1.5v-1h4zm-4 7.5h3v-1h1V15h-4zM6 11H4.5V8H6zm5.5 0H10V8h1.5zM8.75 5H10v3H8.5V5h-1v3H6V5h1.25V3h1.5z");
}

</style>
