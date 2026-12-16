<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/k3xjdfn8l.css';
import '../../css/f/f7vfrgbou.css';
import '../../css/t/t6pzwzmxb.css';
import '../../css/k/ki45ahbcd.css';
import '../../css/l/lmt0_ab0m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="k3xjdfn8l wm-k"/><path class="f7vfrgbou wm-a"/><path class="t6pzwzmxb wm-k"/><path class="ki45ahbcd wm-a"/><path class="lmt0_ab0m wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:monitor-speaker-sketch" /></template>
