<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/o/olby6qb0l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="olby6qb0l"/><line x1="12" x2="12" y1="12.5" y2="18"/><line x1="14.38" x2="9.62" y1="13.88" y2="16.63"/><line x1="14.38" x2="9.62" y1="16.63" y2="13.88"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cold-chain" /></template>
