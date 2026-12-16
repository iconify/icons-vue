<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/ipt17bbrp.css';
import '../../css/q/qdfhlebxk.css';
import '../../css/g/gd3_xu4jf.css';
import '../../css/c/c0ugyb0ij.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ipt17bbrp wm-k"/><path class="qdfhlebxk wm-a"/><path class="gd3_xu4jf wm-k"/><path class="c0ugyb0ij wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:redo-2-sketch" /></template>
