<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/a/a9uarxbvm.css';
import '../../css/w/ww5ok4bvg.css';
import '../../css/f/fgja-cb9z.css';
import '../../css/j/jasib-sek.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="a9uarxbvm"/><path class="wm-shadow ww5ok4bvg"/><path class="fgja-cb9z"/><path class="jasib-sek wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:signal-high-engrave" /></template>
