<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lxx9n6h1a.css';
import '../../css/x/xr-tb39_u.css';
import '../../css/x/xriyyfb-n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lxx9n6h1a"/><path class="xr-tb39_u"/><circle class="xriyyfb-n"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:undo-dot" /></template>
