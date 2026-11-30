<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/p/pm4cvlhob.css';
import '../../css/g/g82h9sb_i.css';
import '../../css/l/lbomothhx.css';
import '../../css/w/wyo6qccts.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="pm4cvlhob"/><path class="g82h9sb_i"/><path class="lbomothhx"/><path class="wyo6qccts"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:axis-3d" /></template>
