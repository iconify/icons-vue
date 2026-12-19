<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e9m0ztpsc.css';
import '../../css/g/gq1jjnbrf.css';
import '../../css/e/e-55ylbla.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e9m0ztpsc"/><path class="gq1jjnbrf"/><path class="e-55ylbla"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:award-broken" /></template>
