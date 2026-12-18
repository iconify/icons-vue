<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ux2phj93n.css';
import '../../css/x/xim37-bfp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ux2phj93n"/><line x1="5" x2="19" y1="7.5" y2="7.5"/><path class="xim37-bfp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:shorts" /></template>
