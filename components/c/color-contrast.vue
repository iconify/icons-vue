<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/j/jgjjp7t-j.css';
import '../../css/j/jkdoq0b3b.css';
import '../../css/g/gv8-kxdyd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="jgjjp7t-j"/><line x1="12" x2="12" y1="3" y2="21"/><path class="jkdoq0b3b"/><line x1="5.67" x2="9.33" y1="13.5" y2="13.5"/><path class="gv8-kxdyd"/><line x1="14.67" x2="18.33" y1="13.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:color-contrast" /></template>
