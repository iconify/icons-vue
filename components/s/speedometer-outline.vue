<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/u/uys4n6buq.css';
import '../../css/n/nkqgr5t4b.css';
import '../../css/p/pbcadnbiu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="uys4n6buq"/><path class="nkqgr5t4b"/><path class="pbcadnbiu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:speedometer-outline" /></template>
