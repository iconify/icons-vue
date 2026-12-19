<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a_4--m-4l.css';
import '../../css/p/p5cve2bgh.css';
import '../../css/m/m-ghnpsnw.css';
import '../../css/x/x3bnw-b7g.css';
import '../../css/k/k2_lkubhc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="a_4--m-4l"/><path class="p5cve2bgh"/><path class="m-ghnpsnw"/><path class="x3bnw-b7g"/><path class="k2_lkubhc"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:bus" /></template>
