<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/z/zfwns2usd.css';
import '../../css/p/p5y0n3b6s.css';
import '../../css/a/a3as68b0g.css';
import '../../css/b/b25o0sbpd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="wm-k zfwns2usd"/><path class="p5y0n3b6s wm-a"/><path class="a3as68b0g wm-k"/><path class="b25o0sbpd wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:arrow-right-left-sketch" /></template>
