<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/ln3uxrb9h.css';
import '../../css/c/cpelftd5q.css';
import '../../css/q/q71selbya.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="ln3uxrb9h"/><path class="cpelftd5q"/><path class="q71selbya"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:vector-line" /></template>
