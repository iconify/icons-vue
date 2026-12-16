<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/t/tczw_hbsg.css';
import '../../css/b/bd0hqhbht.css';
import '../../css/c/chmpg6qsk.css';
import '../../css/y/yy6dr2b9g.css';
import '../../css/n/nh27yvbeu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="tczw_hbsg"><path class="bd0hqhbht wm-k"/><path class="chmpg6qsk wm-shadow"/><path class="wm-k yy6dr2b9g"/><path class="nh27yvbeu wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:elephant-engrave" /></template>
