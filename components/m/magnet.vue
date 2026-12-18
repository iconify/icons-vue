<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/he7a52kab.css';
import '../../css/u/utlv8v3lh.css';
import '../../css/g/g3aqgbckv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="he7a52kab"/><path class="utlv8v3lh"/><path class="g3aqgbckv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:magnet" /></template>
