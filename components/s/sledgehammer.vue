<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/iytsdgb0w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="iytsdgb0w"/><line x1="10.77" x2="19.36" y1="10.77" y2="19.36"/><line x1="4.73" x2="8.55" y1="9.18" y2="13"/><line x1="9.18" x2="13" y1="4.73" y2="8.55"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sledgehammer" /></template>
