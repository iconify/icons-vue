<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/rtqrd0bik.css';
import '../../css/l/lp7h_jbar.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="rtqrd0bik"/><path class="lp7h_jbar"/><line x1="3" x2="21" y1="21" y2="21"/><line x1="8.5" x2="8.5" y1="8.5" y2="13"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stand-mixer" /></template>
