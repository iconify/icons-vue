<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qic2gemcg.css';
import '../../css/u/u2r_hsiae.css';
import '../../css/g/gxz2m4boe.css';
import '../../css/s/s6clicnsp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qic2gemcg"/><path class="u2r_hsiae"/><path class="gxz2m4boe"/><path class="s6clicnsp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-cycle" /></template>
