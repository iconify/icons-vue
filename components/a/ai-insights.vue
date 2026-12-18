<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u29k8yb2l.css';
import '../../css/z/zivhp9kac.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="u29k8yb2l"/><line x1="9.5" x2="14.5" y1="18.5" y2="18.5"/><line x1="10.5" x2="13.5" y1="21" y2="21"/><path class="zivhp9kac"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:ai-insights" /></template>
