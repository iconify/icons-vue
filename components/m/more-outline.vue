<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/l/l0a5eobfg.css';
import '../../css/x/xqcq8fb8n.css';
import '../../css/a/aby2gllyw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="l0a5eobfg"/><path class="xqcq8fb8n"/><path class="aby2gllyw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:more-outline" /></template>
