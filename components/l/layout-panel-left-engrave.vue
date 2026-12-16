<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/sv3srevqe.css';
import '../../css/i/ilpagibfj.css';
import '../../css/n/ni8sdxbqz.css';
import '../../css/g/g_4pykb_t.css';
import '../../css/g/gzwijwbmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="sv3srevqe wm-k"/><path class="ilpagibfj wm-a"/><path class="ni8sdxbqz wm-shadow"/><path class="g_4pykb_t wm-k"/><path class="gzwijwbmv wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:layout-panel-left-engrave" /></template>
