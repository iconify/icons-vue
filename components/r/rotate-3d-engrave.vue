<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/y2s0me40k.css';
import '../../css/k/k-gh7tb-k.css';
import '../../css/l/l-mwyf6_n.css';
import '../../css/m/mrpsvib8v.css';
import '../../css/e/e4v6jpbkb.css';
import '../../css/f/f37recb-y.css';
import '../../css/p/pe_sdnbss.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k y2s0me40k"/><path class="k-gh7tb-k wm-a"/><path class="l-mwyf6_n wm-shadow"/><path class="mrpsvib8v wm-k"/><path class="e4v6jpbkb wm-k"/><path class="f37recb-y wm-a"/><path class="pe_sdnbss wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:rotate-3d-engrave" /></template>
