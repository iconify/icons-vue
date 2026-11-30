<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gp_8x1bzb.css';
import '../../css/l/lrxycybwx.css';
import '../../css/m/mqx2fxb5j.css';
import '../../css/h/hfcjqcbhg.css';
import '../../css/k/kgpkrpbys.css';
import '../../css/p/pzjtsygqf.css';
import '../../css/e/epqjfdcbv.css';
import '../../css/m/mg_n7lrss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="gp_8x1bzb"><path class="lrxycybwx"/><path class="mqx2fxb5j"/><path class="hfcjqcbhg"/><path class="kgpkrpbys"/><path class="pzjtsygqf"/><path class="epqjfdcbv"/><path class="mg_n7lrss"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:chart-bar-stacked" /></template>
