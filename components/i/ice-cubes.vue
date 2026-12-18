<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hou73ituj.css';
import '../../css/t/tfi9y2i-a.css';
import '../../css/m/ma7n6hbjv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="hou73ituj"/><path class="tfi9y2i-a"/><path class="ma7n6hbjv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ice-cubes" /></template>
