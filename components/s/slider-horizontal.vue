<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/g/gnz91gbqh.css';
import '../../css/s/sgoiqcq6f.css';
import '../../css/w/wf8-013by.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="gnz91gbqh"/><path class="sgoiqcq6f"/><path class="wf8-013by"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:slider-horizontal" /></template>
