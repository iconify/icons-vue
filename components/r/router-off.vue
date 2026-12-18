<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xj2dawb0g.css';
import '../../css/r/r4n3y-bnx.css';
import '../../css/j/j6tnw9bdc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xj2dawb0g"/><line x1="18" x2="19.25" y1="12.5" y2="6"/><circle class="r4n3y-bnx"/><path class="j6tnw9bdc"/><line x1="3" x2="21" y1="3" y2="21"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:router-off" /></template>
