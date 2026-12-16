<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/w/wkzamabjy.css';
import '../../css/g/gfu6y5uzc.css';
import '../../css/l/ldnzbwgnc.css';
import '../../css/o/ocwslib9i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wkzamabjy"/><path class="gfu6y5uzc wm-a"/><path class="ldnzbwgnc wm-k"/><path class="ocwslib9i wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:badge-help-sketch" /></template>
