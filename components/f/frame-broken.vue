<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/yt5a-vfyk.css';
import '../../css/r/rukuhxbsy.css';
import '../../css/m/m5izxujgs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="yt5a-vfyk"/><path class="rukuhxbsy"/><path class="m5izxujgs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:frame-broken" /></template>
