<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/x6ptv_byv.css';
import '../../css/t/tf5wieb4w.css';
import '../../css/z/z400lsblr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="x6ptv_byv"/><path class="tf5wieb4w"/><path class="z400lsblr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-big-right-sketch" /></template>
