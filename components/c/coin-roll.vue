<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/ae9xghfqa.css';
import '../../css/i/ifo9y3bwt.css';
import '../../css/y/y39qks2dx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ae9xghfqa"/><path class="ifo9y3bwt"/><path class="y39qks2dx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coin-roll" /></template>
