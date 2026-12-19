<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/fw5gdlb_g.css';
import '../../css/w/wc31u6q3e.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/y/yzvkhlnms.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="fw5gdlb_g"/><path class="wc31u6q3e"/><path class="qkllh3m2d"/><path class="yzvkhlnms"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:code-2-twotone" /></template>
