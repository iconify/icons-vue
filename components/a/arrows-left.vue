<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dl0xyubfp.css';
import '../../css/e/elrel4q7x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="20" x2="4" y1="7" y2="7"/><path class="dl0xyubfp"/><line x1="20" x2="4" y1="17" y2="17"/><path class="elrel4q7x"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-left" /></template>
