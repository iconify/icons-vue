<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/r/rrrof2b7k.css';
import '../../css/h/hl0eutb0j.css';
import '../../css/g/g-g9tgyve.css';
import '../../css/b/btpssibvm.css';
import '../../css/v/vi3lb2qzp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="rrrof2b7k wm-k"/><path class="hl0eutb0j wm-shadow"/><path class="g-g9tgyve wm-k"/><path class="btpssibvm wm-a"/><path class="vi3lb2qzp wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:map-pinned-engrave" /></template>
