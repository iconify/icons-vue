<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/r/rh_4_-2ku.css';
import '../../css/h/hlavmiexm.css';
import '../../css/w/w5r0y6tec.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="rh_4_-2ku"/><path class="hlavmiexm"/><path class="w5r0y6tec"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:convert-bulk" /></template>
