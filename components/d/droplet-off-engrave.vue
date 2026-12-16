<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zyelyfr_i.css';
import '../../css/o/ol-kpp5cg.css';
import '../../css/y/yiyj1-pyl.css';
import '../../css/i/ihk16bb8f.css';
import '../../css/q/qr4ochb5c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k zyelyfr_i"/><path class="ol-kpp5cg wm-s"/><path class="wm-shadow yiyj1-pyl"/><path class="ihk16bb8f wm-k"/><path class="qr4ochb5c wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:droplet-off-engrave" /></template>
