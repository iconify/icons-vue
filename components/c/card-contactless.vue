<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m8r_f9byh.css';
import '../../css/r/rb894xo9y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="m8r_f9byh"/><line x1="2.5" x2="15.75" y1="12.75" y2="12.75"/><line x1="5.5" x2="8" y1="16.25" y2="16.25"/><path class="rb894xo9y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:card-contactless" /></template>
