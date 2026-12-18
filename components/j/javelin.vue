<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/szy_o7b0j.css';
import '../../css/o/oltl8zbyo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="szy_o7b0j"/><path class="oltl8zbyo"/><line x1="3.25" x2="12.75" y1="14" y2="5.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:javelin" /></template>
