<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f41qddu8g.css';
import '../../css/u/uzv5bw_9n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f41qddu8g"/><path class="uzv5bw_9n"/><line x1="8.5" x2="8.5" y1="19.25" y2="21"/><line x1="11" x2="11" y1="19.25" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:scarf" /></template>
