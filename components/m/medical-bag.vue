<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/k/kw8xtfbfs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="kw8xtfbfs"/><line x1="3" x2="21" y1="11" y2="11"/><line x1="12" x2="12" y1="13.75" y2="18.25"/><line x1="9.75" x2="14.25" y1="16" y2="16"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:medical-bag" /></template>
