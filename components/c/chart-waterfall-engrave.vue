<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/t/tw3sfyn8b.css';
import '../../css/m/m2s_ux-ta.css';
import '../../css/f/f1qq8ugrf.css';
import '../../css/s/sukohubkj.css';
import '../../css/d/d9068bb3u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="tw3sfyn8b wm-k"/><path class="m2s_ux-ta wm-a"/><path class="f1qq8ugrf wm-shadow"/><path class="sukohubkj wm-a"/><path class="d9068bb3u wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-waterfall-engrave" /></template>
