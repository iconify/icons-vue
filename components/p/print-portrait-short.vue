<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/d/dvk7s2yma.css';
import '../../css/s/svgi-wbea.css';
import '../../css/n/no2p_qdyf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="dvk7s2yma"/><path class="svgi-wbea"/><path class="no2p_qdyf"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:print-portrait-short" /></template>
