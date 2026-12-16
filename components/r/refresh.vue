<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/i/ipiih6brt.css';
import '../../css/r/rdywmtbvj.css';
import '../../css/w/wegbnabgq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="ipiih6brt wm-k"/><path class="rdywmtbvj wm-a"/><path class="wegbnabgq wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:refresh" /></template>
