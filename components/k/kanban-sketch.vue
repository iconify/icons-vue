<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/kwnllx_tb.css';
import '../../css/p/pocq2zo9t.css';
import '../../css/d/dcc_asbph.css';
import '../../css/c/c5vwprbpz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="kwnllx_tb wm-a"/><path class="pocq2zo9t wm-k"/><path class="dcc_asbph wm-a"/><path class="c5vwprbpz wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:kanban-sketch" /></template>
