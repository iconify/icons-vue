<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dny9wztgj.css';
import '../../css/l/lw5q9cc5m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="4.5" y2="19.5"/><line x1="8.5" x2="3" y1="12" y2="12"/><path class="dny9wztgj"/><line x1="15.5" x2="21" y1="12" y2="12"/><path class="lw5q9cc5m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-expand-horizontal" /></template>
