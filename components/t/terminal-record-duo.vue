<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hltx1b25m.css';
import '../../css/d/dt0cm9dhy.css';
import '../../css/l/lr6xr698g.css';
import '../../css/j/jwnzolaoe.css';
import '../../css/x/xkvl5huhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hltx1b25m secondary"/><g class="dt0cm9dhy primary"><path class="lr6xr698g"/><path class="jwnzolaoe"/><path class="xkvl5huhg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:terminal-record-duo" /></template>
