<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/o/o16u38ycz.css';
import '../../css/o/ol-kpp5cg.css';
import '../../css/k/kk3rnubmx.css';
import '../../css/i/i4l-9hfqk.css';
import '../../css/q/qr4ochb5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="o16u38ycz wm-k"/><path class="ol-kpp5cg wm-s"/><path class="kk3rnubmx wm-shadow"/><path class="i4l-9hfqk wm-k"/><path class="qr4ochb5c wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:music-off-engrave" /></template>
