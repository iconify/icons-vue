<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/ai1-79ben.css';
import '../../css/b/bqwlj6bwv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ai1-79ben"/><path class="bqwlj6bwv"/><line x1="12" x2="12" y1="13.75" y2="19.25"/><line x1="6" x2="15" y1="10.75" y2="6.25"/><line x1="9" x2="18" y1="12.25" y2="7.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pallet" /></template>
