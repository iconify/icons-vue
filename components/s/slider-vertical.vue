<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l6tglk2jt.css';
import '../../css/x/xvbjhr8df.css';
import '../../css/q/qy6ff7tby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l6tglk2jt"/><path class="xvbjhr8df"/><path class="qy6ff7tby"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:slider-vertical" /></template>
