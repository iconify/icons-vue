<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/j/jy44yqyhv.css';
import '../../css/z/z5bsszboi.css';
import '../../css/t/ti7g0324a.css';
import '../../css/p/pld31xbdx.css';
import '../../css/u/u7l_q6bhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="jy44yqyhv wm-k"/><path class="wm-shine z5bsszboi"/><path class="ti7g0324a wm-shine"/><path class="pld31xbdx wm-shine"/><path class="u7l_q6bhh wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-lunar:file-badge" /></template>
