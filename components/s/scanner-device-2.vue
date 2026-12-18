<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/r/r_v3pmbvg.css';
import '../../css/v/v6-1z05qy.css';
import '../../css/r/r01rxybgl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="r_v3pmbvg"/><path class="v6-1z05qy"/><path class="r01rxybgl"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:scanner-device-2" /></template>
