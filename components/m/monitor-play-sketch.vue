<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/i/ianramewh.css';
import '../../css/p/pbj3bhbrt.css';
import '../../css/y/y13wmab6g.css';
import '../../css/d/dw6ivcb7j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="ianramewh wm-a"/><path class="pbj3bhbrt wm-k"/><path class="wm-a y13wmab6g"/><path class="dw6ivcb7j wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:monitor-play-sketch" /></template>
