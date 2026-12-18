<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m9ubiloym.css';
import '../../css/r/rus9pebka.css';
import '../../css/l/layck3b6d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m9ubiloym"/><circle class="rus9pebka"/><path class="layck3b6d"/><line x1="10.5" x2="13.5" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:screen-time" /></template>
