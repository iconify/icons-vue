<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/w/wx_pnib3k.css';
import '../../css/e/eul735bfe.css';
import '../../css/m/mrm01dj9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="wx_pnib3k"/><path class="eul735bfe"/><path class="mrm01dj9s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:message-edit-outline" /></template>
