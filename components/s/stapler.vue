<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xkjf12b3v.css';
import '../../css/d/dyonn-b0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xkjf12b3v"/><rect class="dyonn-b0y"/><line x1="5.5" x2="5.5" y1="12" y2="15.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:stapler" /></template>
