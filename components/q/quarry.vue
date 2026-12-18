<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p-2m6cclx.css';
import '../../css/a/awj8z3cry.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p-2m6cclx"/><line x1="21.25" x2="16.65" y1="11" y2="6.4"/><path class="awj8z3cry"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:quarry" /></template>
