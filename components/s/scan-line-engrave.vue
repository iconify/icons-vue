<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/k/knwu_bb7f.css';
import '../../css/s/srhmd2x8w.css';
import '../../css/u/u0fu-xb7r.css';
import '../../css/l/l9lv5_bcf.css';
import '../../css/x/x26a8iq1c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="knwu_bb7f wm-k"/><path class="srhmd2x8w wm-a"/><path class="u0fu-xb7r wm-shadow"/><path class="l9lv5_bcf wm-k"/><path class="wm-a x26a8iq1c"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:scan-line-engrave" /></template>
