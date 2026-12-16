<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/ypnagu4os.css';
import '../../css/h/hdeut2b8f.css';
import '../../css/m/m831j6bxh.css';
import '../../css/y/yf1x8hbvp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k ypnagu4os"/><path class="hdeut2b8f wm-a"/><path class="m831j6bxh wm-k"/><path class="wm-a yf1x8hbvp"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-histogram-sketch" /></template>
