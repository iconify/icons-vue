<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/g/g3d6scb3j.css';
import '../../css/l/l__8w_j2y.css';
import '../../css/x/x6uil5b-c.css';
import '../../css/p/ppuc-ijfw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="g3d6scb3j"/><path class="l__8w_j2y"/><path class="x6uil5b-c"/><path class="ppuc-ijfw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:bar-chart-2" /></template>
