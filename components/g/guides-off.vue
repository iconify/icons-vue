<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zpw7dy2wc.css';
import '../../css/r/rfmv_fndn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zpw7dy2wc"/><line x1="11.5" x2="11.5" y1="7.5" y2="5"/><line x1="17.5" x2="17.5" y1="7.5" y2="5"/><line x1="7.5" x2="5" y1="11.5" y2="11.5"/><line x1="7.5" x2="5" y1="17.5" y2="17.5"/><path class="rfmv_fndn"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:guides-off" /></template>
