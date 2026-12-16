<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/nw9d4cb0e.css';
import '../../css/z/zlf3rqbkp.css';
import '../../css/m/mjs-f3vwn.css';
import '../../css/p/p8--h9b1v.css';
import '../../css/g/g2986ybkn.css';
import '../../css/s/swr_yzbwy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="nw9d4cb0e"/><path class="wm-k zlf3rqbkp"/><path class="mjs-f3vwn wm-a"/><path class="p8--h9b1v wm-k"/><path class="g2986ybkn wm-a"/><path class="swr_yzbwy wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:image-play-sketch" /></template>
