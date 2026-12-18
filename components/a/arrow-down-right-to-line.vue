<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e8xu73ujp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="17" y1="4.5" y2="15"/><path class="e8xu73ujp"/><line x1="4" x2="20" y1="19.5" y2="19.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-down-right-to-line" /></template>
