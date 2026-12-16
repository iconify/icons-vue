<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/u/u1_-ldbdq.css';
import '../../css/b/bk9162k4n.css';
import '../../css/b/bcrsdsb1g.css';
import '../../css/f/f57204byg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="u1_-ldbdq wm-k"/><path class="bk9162k4n wm-a"/><path class="bcrsdsb1g wm-k"/><path class="f57204byg wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:text-quote-sketch" /></template>
