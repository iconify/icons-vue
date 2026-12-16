<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/t78rt9qrx.css';
import '../../css/h/hokat06kh.css';
import '../../css/x/xh_aj06ll.css';
import '../../css/g/gehs2bb_i.css';
import '../../css/a/anhz9cbht.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="t78rt9qrx"/><path class="hokat06kh wm-k"/><path class="wm-a xh_aj06ll"/><path class="gehs2bb_i wm-k"/><path class="anhz9cbht wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:messages-square-sketch" /></template>
