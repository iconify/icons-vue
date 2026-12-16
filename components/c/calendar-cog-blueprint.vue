<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s9nmekbvz.css';
import '../../css/u/u-r6mitug.css';
import '../../css/u/u1tpp7tbo.css';
import '../../css/r/ryy03xvcm.css';
import '../../css/i/is9u7wnen.css';
import '../../css/i/i5_yzrbcd.css';
import '../../css/h/hoznpptjw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="s9nmekbvz"><path class="u-r6mitug wm-deco"/><path class="u1tpp7tbo wm-deco"/><path class="ryy03xvcm wm-deco"/><path class="is9u7wnen wm-k"/><path class="i5_yzrbcd wm-a"/><path class="hoznpptjw wm-k"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:calendar-cog-blueprint" /></template>
