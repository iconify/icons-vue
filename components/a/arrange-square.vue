<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/qkllh3m2d.css';
import '../../css/o/orf6rcbgm.css';
import '../../css/x/xoz3ifx3s.css';
import '../../css/o/oh3bfxbot.css';
import '../../css/v/vp_rcsbfv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="qkllh3m2d"/><path class="orf6rcbgm"/><path class="xoz3ifx3s"/><path class="oh3bfxbot"/><path class="vp_rcsbfv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrange-square" /></template>
