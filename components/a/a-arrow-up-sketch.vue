<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zebz34q4w.css';
import '../../css/h/hbsntoz5a.css';
import '../../css/d/dgje39wvr.css';
import '../../css/g/g9nk91b7o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k zebz34q4w"/><path class="hbsntoz5a wm-a"/><path class="dgje39wvr wm-k"/><path class="g9nk91b7o wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:a-arrow-up-sketch" /></template>
