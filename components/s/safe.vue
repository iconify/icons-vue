<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gzszwmmax.css';
import '../../css/x/xp0fpzb4y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="gzszwmmax"/><circle class="xp0fpzb4y"/><line x1="17" x2="17" y1="9.25" y2="13.25"/><line x1="6.5" x2="6.5" y1="19" y2="20.75"/><line x1="17.5" x2="17.5" y1="19" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:safe" /></template>
