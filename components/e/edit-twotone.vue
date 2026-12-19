<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wl_38cf-r.css';
import '../../css/r/ry3iv-6lf.css';
import '../../css/u/u4hebrb6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="wl_38cf-r"/><path class="ry3iv-6lf"/><path class="u4hebrb6g"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:edit-twotone" /></template>
