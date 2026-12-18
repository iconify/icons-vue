<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dojni1e9r.css';
import '../../css/g/gkzx6vbvh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="dojni1e9r"/><line x1="2.5" x2="21.5" y1="8" y2="8"/><path class="gkzx6vbvh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:content-filter" /></template>
