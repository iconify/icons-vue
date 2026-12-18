<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ebg58xbsc.css';
import '../../css/z/zy_gb-usq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="2.5" x2="21.5" y1="4" y2="4"/><path class="ebg58xbsc"/><path class="zy_gb-usq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:presentation-share" /></template>
