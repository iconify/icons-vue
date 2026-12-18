<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ucl0xbbjf.css';
import '../../css/e/ebfhc3bac.css';
import '../../css/h/hodyelmpx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ucl0xbbjf"/><path class="ebfhc3bac"/><path class="hodyelmpx"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:download" /></template>
