<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/s/sv0c39bkq.css';
import '../../css/o/ot_1jemuk.css';
import '../../css/d/d_r0albiw.css';
import '../../css/i/ijgvw7afo.css';
import '../../css/b/b1-xj2b9r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><defs><linearGradient id="SVGbPzLybYd" x1="10.5" x2="14.5" y1="4.01" y2="20" gradientUnits="userSpaceOnUse"><stop offset="0" class="sv0c39bkq"/><stop offset=".4" class="sv0c39bkq"/><stop offset="1" class="ot_1jemuk"/></linearGradient></defs><path class="d_r0albiw wm-k"/><path class="ijgvw7afo wm-deco"/><path fill="url(#SVGbPzLybYd)" class="b1-xj2b9r wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-valentine:text-quote" /></template>
