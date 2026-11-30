<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/e/ej-r0f01k.css';
import '../../css/y/yyswytbkd.css';
import '../../css/b/b_dv65b8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ej-r0f01k"/><path class="yyswytbkd"/><path class="b_dv65b8k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rotate-ccw-clock" /></template>
