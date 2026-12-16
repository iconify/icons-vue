<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/h/hmt12pb6f.css';
import '../../css/f/fgw0mhb0k.css';
import '../../css/m/mum2vq3xt.css';
import '../../css/p/pc_b6na8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="hmt12pb6f"/><path class="fgw0mhb0k wm-k"/><path class="mum2vq3xt wm-k"/><path class="pc_b6na8b wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rose-bouquet-sketch" /></template>
