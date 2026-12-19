<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uwu6t5des.css';
import '../../css/u/u4fktubbc.css';
import '../../css/f/fqfo3z1lb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uwu6t5des"/><path class="u4fktubbc"/><path class="fqfo3z1lb"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:direct-send-bulk" /></template>
