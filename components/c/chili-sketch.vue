<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/x/xy2hf6byp.css';
import '../../css/y/yrppj-qxd.css';
import '../../css/q/q6s33vbvv.css';
import '../../css/k/kvretqlns.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k xy2hf6byp"/><path class="wm-a yrppj-qxd"/><path class="q6s33vbvv wm-k"/><path class="kvretqlns wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:chili-sketch" /></template>
