<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/lbbsot1fk.css';
import '../../css/p/ppycbm0hb.css';
import '../../css/y/ysluqfg-a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lbbsot1fk"/><path class="ppycbm0hb"/><path class="ysluqfg-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:gauge" /></template>
