<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/p/pn1izzbbg.css';
import '../../css/w/wc5icnb5g.css';
import '../../css/j/j7heflb0r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="pn1izzbbg"/><path class="wc5icnb5g"/><path class="j7heflb0r"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-big-down-sketch" /></template>
