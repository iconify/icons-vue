<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/zkjqy2wsg.css';
import '../../css/r/rbib5ybhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="zkjqy2wsg"/><line x1="12" x2="12" y1="14.5" y2="17"/><rect class="rbib5ybhc"/><line x1="3" x2="10" y1="19" y2="19"/><line x1="14" x2="21" y1="19" y2="19"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:folder-network" /></template>
