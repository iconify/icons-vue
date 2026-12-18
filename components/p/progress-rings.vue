<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/bhh_m-bkm.css';
import '../../css/i/ix4_2j0xj.css';
import '../../css/y/yenjpdbhl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="bhh_m-bkm"/><path class="ix4_2j0xj"/><path class="yenjpdbhl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:progress-rings" /></template>
