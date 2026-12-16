<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/j/ja35uebrs.css';
import '../../css/b/bzfdxpbcv.css';
import '../../css/x/xe1y0bbmu.css';
import '../../css/a/aso45rq7c.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="ja35uebrs wm-deco"/><path class="bzfdxpbcv wm-k"/><path class="wm-a xe1y0bbmu"/><path class="aso45rq7c wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:spy-blueprint" /></template>
