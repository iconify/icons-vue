<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/n/nh234736g.css';
import '../../css/n/n_gkl3b9p.css';
import '../../css/x/xmklpoezy.css';
import '../../css/x/x5y-ztd0i.css';
import '../../css/y/yj15hcyks.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="nh234736g"/><path class="n_gkl3b9p"/><line x1="8" x2="10.75" y1="15" y2="15"/><line x1="13.25" x2="16" y1="15" y2="15"/><circle class="xmklpoezy"/><circle class="x5y-ztd0i"/><circle class="yj15hcyks"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eye-chart" /></template>
