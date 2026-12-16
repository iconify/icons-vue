<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/n/niy85mllf.css';
import '../../css/m/mfdl30bsi.css';
import '../../css/m/moze05_ux.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="niy85mllf"/><path class="mfdl30bsi wm-k"/><path class="moze05_ux wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:layout-panel-left-sketch" /></template>
