<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sz8t-lb0o.css';
import '../../css/a/a8jdp_b9w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="4" y1="3.5" y2="20.5"/><line x1="12" x2="12" y1="3.5" y2="20.5"/><line x1="20" x2="20" y1="3.5" y2="20.5"/><path class="sz8t-lb0o"/><path class="a8jdp_b9w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chart-parallel" /></template>
