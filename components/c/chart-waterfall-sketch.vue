<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/y/y-n35-gby.css';
import '../../css/m/muc_h28_z.css';
import '../../css/u/u-37sc8wv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-a y-n35-gby"/><path class="muc_h28_z wm-k"/><path class="u-37sc8wv wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chart-waterfall-sketch" /></template>
