<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i_ckwjjpd.css';
import '../../css/r/r2a14bb_k.css';
import '../../css/b/bzdzmhb8n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i_ckwjjpd wm-a"/><path class="r2a14bb_k wm-k"/><path class="bzdzmhb8n wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:tv-minimal-sketch" /></template>
