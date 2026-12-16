<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yaj7m7bdf.css';
import '../../css/o/o3qzk-b-j.css';
import '../../css/i/i5mu1-mdd.css';
import '../../css/s/sgn_bmkoh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k yaj7m7bdf"/><path class="o3qzk-b-j wm-k"/><path class="i5mu1-mdd wm-k"/><path class="sgn_bmkoh wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:pichkari-sketch" /></template>
