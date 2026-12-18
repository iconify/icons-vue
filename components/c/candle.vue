<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vmza5i_gt.css';
import '../../css/l/l2ypqxbao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="vmza5i_gt"/><line x1="6" x2="18" y1="21" y2="21"/><line x1="12" x2="12" y1="10.5" y2="9.25"/><path class="l2ypqxbao"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:candle" /></template>
