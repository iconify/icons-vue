<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/l/lm0hvyb3v.css';
import '../../css/u/u053xpb7b.css';
import '../../css/v/vuf6r5ugf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="lm0hvyb3v wm-k"/><path class="u053xpb7b wm-shine"/><path class="vuf6r5ugf wm-shine"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-lunar:folder-input" /></template>
