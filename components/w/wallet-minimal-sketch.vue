<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/s/s60haswrd.css';
import '../../css/b/barcn-1xr.css';
import '../../css/q/q3lu8l38q.css';
import '../../css/k/kn6hg5b1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="s60haswrd"/><path class="barcn-1xr wm-a"/><path class="q3lu8l38q wm-k"/><path class="kn6hg5b1w wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:wallet-minimal-sketch" /></template>
