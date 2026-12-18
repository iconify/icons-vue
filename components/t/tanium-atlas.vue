<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tufvi6_dp.css';
import '../../css/i/i40r2tb8q.css';
import '../../css/r/rvv506-nr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":512,"height":512};
const content = `<linearGradient id="SVGXQgU6wSy" x1="39.2" x2="463.6" y1="83" y2="429" gradientUnits="userSpaceOnUse"><stop offset="0" class="tufvi6_dp"/><stop offset="1" class="i40r2tb8q"/></linearGradient><path fill="url(#SVGXQgU6wSy)" class="rvv506-nr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="selfhst:tanium-atlas" /></template>
