<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/p/prx551bsr.css';
import '../../css/m/ml5_x3arc.css';
import '../../css/u/ux5uo508u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="prx551bsr"/><path class="ml5_x3arc"/><path class="ux5uo508u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:user-check-2" /></template>
