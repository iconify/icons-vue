<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/i/idn0l-hmi.css';
import '../../css/h/hs5bzzs6p.css';
import '../../css/c/csdvbdcru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="idn0l-hmi"/><path class="hs5bzzs6p"/><path class="csdvbdcru"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:logout" /></template>
