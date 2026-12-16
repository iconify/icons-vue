<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l5eak3k2p.css';
import '../../css/w/wg1un1bmy.css';
import '../../css/l/ld1xhccvo.css';
import '../../css/r/rnbvqsmgl.css';
import '../../css/d/d8d5asrbg.css';
import '../../css/r/rabqvwgpe.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="l5eak3k2p"><path class="wg1un1bmy wm-shadow"/><path class="ld1xhccvo wm-shadow"/><path class="rnbvqsmgl wm-shadow"/><path class="d8d5asrbg wm-k"/><path class="rabqvwgpe wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-brutal:tickets-plane" /></template>
