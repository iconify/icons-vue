<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/f/fz24rgb_m.css';
import '../../css/s/s6lt3tbyo.css';
import '../../css/t/t3k5yxbka.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="fz24rgb_m"/><path class="s6lt3tbyo"/><path class="t3k5yxbka"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:line-arrow-down-broken" /></template>
