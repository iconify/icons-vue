<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qzf-4bvyu.css';
import '../../css/x/x0ed1euan.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qzf-4bvyu"/><line x1="18" x2="18" y1="10" y2="3.5"/><path class="x0ed1euan"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:uptime" /></template>
