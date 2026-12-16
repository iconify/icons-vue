<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/q/qc3-xj6-i.css';
import '../../css/m/mxdv7qadd.css';
import '../../css/h/hpbxmhb5n.css';
import '../../css/c/c9c98qbqi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="qc3-xj6-i wm-deco"/><path class="mxdv7qadd wm-k"/><path class="hpbxmhb5n wm-k"/><path class="c9c98qbqi wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:lamp-floor-sketch" /></template>
