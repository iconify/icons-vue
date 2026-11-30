<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hzx698cyi.css';
import '../../css/c/cw-f85bhf.css';
import '../../css/e/e7znfcb5e.css';
import '../../css/v/vh846bbpd.css';
import '../../css/z/zistk-b0s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><mask id="SVGNWar7kcp" width="72" height="72" x="-24" y="-24" maskUnits="userSpaceOnUse"><rect class="hzx698cyi"/><path class="cw-f85bhf"/><path class="e7znfcb5e"/></mask><g mask="url(#SVGNWar7kcp)"><path class="vh846bbpd"/><path class="zistk-b0s"/></g></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:message-quote-filled" /></template>
