<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xkudgobyg.css';
import '../../css/k/k1n8ae7_y.css';
import '../../css/t/tz9zsub4g.css';
import '../../css/u/ukyjbcb7j.css';
import '../../css/r/rxs2_1b-r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="xkudgobyg"/><circle class="k1n8ae7_y"/><line x1="11.25" x2="15.75" y1="10.75" y2="7.75"/><line x1="11.25" x2="15.75" y1="13.25" y2="16.25"/><circle class="tz9zsub4g"/><circle class="ukyjbcb7j"/><circle class="rxs2_1b-r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:lidar" /></template>
