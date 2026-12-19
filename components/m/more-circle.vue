<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wvo7txbkg.css';
import '../../css/y/yhm3ergsu.css';
import '../../css/y/yel7nqk4w.css';
import '../../css/y/yfktqp9rd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wvo7txbkg"/><path class="yhm3ergsu"/><path class="yel7nqk4w"/><path class="yfktqp9rd"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:more-circle" /></template>
