<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/as33p369p.css';
import '../../css/i/ii5tkpb4a.css';
import '../../css/y/yrp7xbbab.css';
import '../../css/a/ant779bbo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="as33p369p"/><path class="ii5tkpb4a wm-k"/><path class="wm-k yrp7xbbab"/><path class="ant779bbo wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:map-pinned-sketch" /></template>
