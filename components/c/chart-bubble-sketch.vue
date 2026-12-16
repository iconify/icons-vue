<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/e/ehy9g_b8z.css';
import '../../css/d/dkutmyhuj.css';
import '../../css/a/ab7q8dxpv.css';
import '../../css/r/rk0qx2c4q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ehy9g_b8z"/><path class="dkutmyhuj wm-a"/><path class="ab7q8dxpv wm-k"/><path class="rk0qx2c4q wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-bubble-sketch" /></template>
