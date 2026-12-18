<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gy4eh5b3h.css';
import '../../css/b/bkvxchb8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gy4eh5b3h"/><line x1="10.5" x2="10.5" y1="3" y2="18"/><path class="bkvxchb8l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:golf" /></template>
