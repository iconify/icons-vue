<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1pwzibhb.css';
import '../../css/x/xjxqslyzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1pwzibhb"/><line x1="21.25" x2="11" y1="2.75" y2="13"/><path class="xjxqslyzy"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cyber-attack" /></template>
