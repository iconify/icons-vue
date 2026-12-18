<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gw6mnjb6q.css';
import '../../css/p/ph0g1uwgl.css';
import '../../css/l/l7j7y3bma.css';
import '../../css/v/vnjocdbga.css';
import '../../css/e/e3qpqfb1y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gw6mnjb6q"/><rect class="ph0g1uwgl"/><line x1="4.75" x2="19.25" y1="16" y2="16"/><circle class="l7j7y3bma"/><circle class="vnjocdbga"/><circle class="e3qpqfb1y"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arcade-machine" /></template>
