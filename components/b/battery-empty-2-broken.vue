<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/h9gpc3too.css';
import '../../css/y/ywa1l_bxk.css';
import '../../css/w/wd-euub-d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="h9gpc3too"/><path class="ywa1l_bxk"/><path class="wd-euub-d"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:battery-empty-2-broken" /></template>
