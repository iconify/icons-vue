<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/z/zyx_yod3l.css';
import '../../css/c/c8ufk8bwh.css';
import '../../css/r/rbzq4bjzv.css';
import '../../css/i/ixr6mvb1w.css';
import '../../css/a/abs7q3r7t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="wm-deco zyx_yod3l"/><path class="c8ufk8bwh wm-deco"/><path class="rbzq4bjzv wm-deco"/><path class="ixr6mvb1w wm-k"/><path class="abs7q3r7t wm-a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:boxing-glove-blueprint" /></template>
