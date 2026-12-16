<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x-a2xpm2g.css';
import '../../css/s/sa8azp-xt.css';
import '../../css/z/z29s6hutx.css';
import '../../css/m/mbqlp1w6k.css';
import '../../css/v/v9lqegrhv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k x-a2xpm2g"/><path class="sa8azp-xt wm-a"/><path class="wm-shadow z29s6hutx"/><path class="mbqlp1w6k wm-k"/><path class="v9lqegrhv wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:a-arrow-up-engrave" /></template>
