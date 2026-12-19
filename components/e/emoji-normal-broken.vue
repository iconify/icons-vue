<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/swhxccbhb.css';
import '../../css/w/wi5fx_brh.css';
import '../../css/c/cd1z8-b3i.css';
import '../../css/t/tocm8-b6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="swhxccbhb"/><path class="wi5fx_brh"/><path class="cd1z8-b3i"/><path class="tocm8-b6b"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:emoji-normal-broken" /></template>
