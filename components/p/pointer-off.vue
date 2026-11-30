<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/x/xjw-ab3vk.css';
import '../../css/m/mka31--hn.css';
import '../../css/p/pkt4bbcba.css';
import '../../css/b/bo8lijzbj.css';
import '../../css/q/q2-tthb-a.css';
import '../../css/s/sxs-rfblv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="xjw-ab3vk"/><path class="mka31--hn"/><path class="pkt4bbcba"/><path class="bo8lijzbj"/><path class="q2-tthb-a"/><path class="sxs-rfblv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pointer-off" /></template>
