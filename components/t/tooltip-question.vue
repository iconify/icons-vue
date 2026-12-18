<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/f7x5_1bej.css';
import '../../css/x/xf4greboa.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="f7x5_1bej"/><line x1="7" x2="17" y1="10.5" y2="10.5"/><path class="xf4greboa"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:tooltip-question" /></template>
