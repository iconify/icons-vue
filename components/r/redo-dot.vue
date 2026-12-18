<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lgyyb3b8w.css';
import '../../css/j/j8m2_q44j.css';
import '../../css/d/dp9gem99m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lgyyb3b8w"/><path class="j8m2_q44j"/><circle class="dp9gem99m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:redo-dot" /></template>
