<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iiqkhfbwa.css';
import '../../css/o/o6tr8k-sm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="iiqkhfbwa"/><line x1="14.5" x2="14.5" y1="12" y2="17"/><path class="o6tr8k-sm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coins" /></template>
