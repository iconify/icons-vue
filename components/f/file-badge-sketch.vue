<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/i-pns0bnm.css';
import '../../css/z/zlke4bbod.css';
import '../../css/e/eaipqjtzd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="i-pns0bnm"/><path class="wm-k zlke4bbod"/><path class="eaipqjtzd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-badge-sketch" /></template>
