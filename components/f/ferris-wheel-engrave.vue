<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/f/fpr_-p0ko.css';
import '../../css/d/d2oe58iro.css';
import '../../css/o/o0k5ydb-w.css';
import '../../css/d/dtzrgd2_v.css';
import '../../css/b/bpms0i0et.css';
import '../../css/u/uxlxe02kk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="fpr_-p0ko wm-k"/><path class="d2oe58iro wm-a"/><path class="o0k5ydb-w wm-shadow"/><path class="dtzrgd2_v wm-k"/><path class="bpms0i0et wm-a"/><path class="uxlxe02kk wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:ferris-wheel-engrave" /></template>
