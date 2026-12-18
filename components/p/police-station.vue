<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a_o20688x.css';
import '../../css/a/abox5ub9w.css';
import '../../css/e/e68qocbbm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a_o20688x"/><line x1="3.5" x2="20.5" y1="21" y2="21"/><path class="abox5ub9w"/><line x1="6.75" x2="7.75" y1="4.25" y2="5.25"/><line x1="17.25" x2="16.25" y1="4.25" y2="5.25"/><path class="e68qocbbm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:police-station" /></template>
