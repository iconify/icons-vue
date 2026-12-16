<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/h/hfdig7b0e.css';
import '../../css/a/abs7q3r7t.css';
import '../../css/i/ixr6mvb1w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="hfdig7b0e"/><path class="abs7q3r7t wm-a"/><path class="ixr6mvb1w"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:boxing-glove-duo" /></template>
