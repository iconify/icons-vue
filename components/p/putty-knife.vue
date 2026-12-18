<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e0shcrbpl.css';
import '../../css/i/i8w_36mjc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="e0shcrbpl"/><path class="i8w_36mjc"/><line x1="12" x2="12" y1="5.5" y2="8.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:putty-knife" /></template>
