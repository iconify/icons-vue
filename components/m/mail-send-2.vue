<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ipq1z-bjh.css';
import '../../css/d/d8ztn7xhg.css';
import '../../css/x/xu2djub0x.css';
import '../../css/e/e8tkabp9z.css';
import '../../css/t/txdf20b2k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ipq1z-bjh"><path class="d8ztn7xhg"/><path class="xu2djub0x"/><path class="e8tkabp9z"/><path class="txdf20b2k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:mail-send-2" /></template>
