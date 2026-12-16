<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/uw6j9qe0a.css';
import '../../css/b/bhlip6blp.css';
import '../../css/u/um2odhynx.css';
import '../../css/n/nygigbe_u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="uw6j9qe0a"/><path class="bhlip6blp wm-shadow"/><path class="um2odhynx"/><path class="nygigbe_u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:cable-car-engrave" /></template>
