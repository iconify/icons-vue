<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/wmsufab9b.css';
import '../../css/t/tv_7-db6u.css';
import '../../css/o/okdwpcc_f.css';
import '../../css/t/th4pibbod.css';
import '../../css/u/u3y8d8bpp.css';
import '../../css/i/iw-q-ubdh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wmsufab9b"/><path class="tv_7-db6u wm-k"/><path class="okdwpcc_f wm-k"/><path class="th4pibbod wm-k"/><path class="u3y8d8bpp wm-deco"/><path class="iw-q-ubdh wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:jalebi-sketch" /></template>
