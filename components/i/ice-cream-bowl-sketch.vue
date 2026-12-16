<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/xz5k_nbwa.css';
import '../../css/z/zuiqsubbx.css';
import '../../css/g/g67i24bws.css';
import '../../css/u/u72wd976h.css';
import '../../css/t/teupd0ton.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="xz5k_nbwa"/><path class="wm-k zuiqsubbx"/><path class="g67i24bws wm-a"/><path class="u72wd976h wm-k"/><path class="teupd0ton wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ice-cream-bowl-sketch" /></template>
