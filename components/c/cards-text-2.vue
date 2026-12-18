<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l16hze84j.css';
import '../../css/y/yx-m5ccfb.css';
import '../../css/v/v__bkp4wh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l16hze84j"/><path class="yx-m5ccfb"/><path class="v__bkp4wh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:cards-text-2" /></template>
