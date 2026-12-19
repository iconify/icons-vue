<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/o/ow86d7rmj.css';
import '../../css/w/wakkbha5e.css';
import '../../css/i/igb3a5bhh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="ow86d7rmj"/><path class="wakkbha5e"/><path class="igb3a5bhh"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:hashtag-down-bulk" /></template>
