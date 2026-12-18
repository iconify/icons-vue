<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/p0rgbyz9w.css';
import '../../css/j/jx7ikrbsj.css';
import '../../css/w/w5adhdbom.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="p0rgbyz9w"/><rect class="jx7ikrbsj"/><line x1="8.5" x2="15.5" y1="10.75" y2="10.75"/><line x1="7.25" x2="5.25" y1="14" y2="20.75"/><line x1="16.75" x2="18.75" y1="14" y2="20.75"/><path class="w5adhdbom"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lifeguard-tower" /></template>
