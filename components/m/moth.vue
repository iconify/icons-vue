<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1dm0rb3d.css';
import '../../css/f/fv956p-1m.css';
import '../../css/a/al14g-45j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1dm0rb3d"/><circle class="fv956p-1m"/><circle class="al14g-45j"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:moth" /></template>
