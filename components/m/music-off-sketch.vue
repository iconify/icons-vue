<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/bm18yo05t.css';
import '../../css/w/w38xf4xus.css';
import '../../css/u/upn7ghb7z.css';
import '../../css/n/ntj6p8bcb.css';
import '../../css/p/p3gu1bned.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="bm18yo05t"/><path class="w38xf4xus wm-k"/><path class="upn7ghb7z wm-s"/><path class="ntj6p8bcb wm-k"/><path class="p3gu1bned wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:music-off-sketch" /></template>
