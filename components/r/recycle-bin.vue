<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i1p3fu2aj.css';
import '../../css/m/m6s_pvbhs.css';
import '../../css/x/xr83fdcmc.css';
import '../../css/q/qezjhtb2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i1p3fu2aj"/><line x1="3.5" x2="20.5" y1="7" y2="7"/><path class="m6s_pvbhs"/><path class="xr83fdcmc"/><path class="qezjhtb2k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:recycle-bin" /></template>
