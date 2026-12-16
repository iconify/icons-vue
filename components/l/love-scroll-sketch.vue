<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/j/jybddkb9b.css';
import '../../css/b/b7h8_dkvw.css';
import '../../css/z/zg03opbel.css';
import '../../css/g/ggz880bws.css';
import '../../css/a/arje6j2gi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="jybddkb9b"/><path class="b7h8_dkvw wm-k"/><path class="wm-k zg03opbel"/><path class="ggz880bws wm-a"/><path class="arje6j2gi wm-s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:love-scroll-sketch" /></template>
