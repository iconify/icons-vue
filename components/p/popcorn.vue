<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bg9ydindv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bg9ydindv"/><line x1="9.5" x2="9.9" y1="12.25" y2="18.25"/><line x1="14.5" x2="14.1" y1="12.25" y2="18.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:popcorn" /></template>
