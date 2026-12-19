<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j7fmnlb4r.css';
import '../../css/x/xj3y3eb2h.css';
import '../../css/c/c5mf0sgjz.css';
import '../../css/g/gqkeb5bbl.css';
import '../../css/p/pxstdegmc.css';
import '../../css/l/lrhp65bse.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="j7fmnlb4r"><path class="xj3y3eb2h"/><path class="c5mf0sgjz"/><path class="gqkeb5bbl"/><path class="pxstdegmc"/><path class="lrhp65bse"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:gift-broken" /></template>
