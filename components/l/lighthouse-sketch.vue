<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/irmob5biq.css';
import '../../css/e/ey2qh3bsf.css';
import '../../css/e/el73uac6n.css';
import '../../css/o/ojfie5dcv.css';
import '../../css/o/oe8s5xbbc.css';
import '../../css/l/lg5ib7b6y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="irmob5biq wm-k"/><path class="ey2qh3bsf wm-a"/><path class="el73uac6n wm-s"/><path class="ojfie5dcv wm-k"/><path class="oe8s5xbbc wm-a"/><path class="lg5ib7b6y wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lighthouse-sketch" /></template>
