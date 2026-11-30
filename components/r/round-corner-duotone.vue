<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/y/y90hd9b3s.css';
import '../../css/g/gccu0mlra.css';
import '../../css/y/yh251lrhr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="y90hd9b3s"/><path class="gccu0mlra"/><path class="yh251lrhr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:round-corner-duotone" /></template>
