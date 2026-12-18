<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hjru5mbwv.css';
import '../../css/t/txo8htozp.css';
import '../../css/m/mgx6xj9mp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="hjru5mbwv"/><path class="txo8htozp"/><rect class="mgx6xj9mp"/><line x1="7" x2="17" y1="11.5" y2="11.5"/><line x1="7" x2="17" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:punching-bag" /></template>
