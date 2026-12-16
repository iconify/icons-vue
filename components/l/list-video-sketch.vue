<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x109u80-t.css';
import '../../css/e/el0hnud3n.css';
import '../../css/n/n39t9mu4x.css';
import '../../css/y/yb-uwvfxv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="x109u80-t"/><path class="el0hnud3n wm-k"/><path class="n39t9mu4x wm-k"/><path class="wm-a yb-uwvfxv"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:list-video-sketch" /></template>
