<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/yih7_bqrf.css';
import '../../css/e/e2dwpwb5f.css';
import '../../css/n/nfcq-9bxl.css';
import '../../css/b/bymrjbwvt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="yih7_bqrf"/><path class="e2dwpwb5f wm-shadow"/><path class="nfcq-9bxl"/><path class="bymrjbwvt"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:castle-engrave" /></template>
