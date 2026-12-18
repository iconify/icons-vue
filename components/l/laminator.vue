<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/t/tafpb-bae.css';
import '../../css/a/al14g-45j.css';
import '../../css/x/xk4kwkbbq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="tafpb-bae"/><line x1="6.5" x2="14.5" y1="10" y2="10"/><circle class="al14g-45j"/><path class="xk4kwkbbq"/><line x1="10" x2="14" y1="18.5" y2="15.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:laminator" /></template>
