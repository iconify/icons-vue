<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/r5saqfbaq.css';
import '../../css/j/jdtmqhlpq.css';
import '../../css/w/w2u64abph.css';
import '../../css/z/zfbcmyb6h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="r5saqfbaq wm-k"/><path class="jdtmqhlpq wm-a"/><path class="w2u64abph wm-k"/><path class="wm-a zfbcmyb6h"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:drafting-compass-sketch" /></template>
