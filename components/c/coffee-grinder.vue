<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vbylwrb-u.css';
import '../../css/v/vrbbmcbmw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="vbylwrb-u"/><path class="vrbbmcbmw"/><line x1="9.5" x2="14.5" y1="16.25" y2="16.25"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:coffee-grinder" /></template>
