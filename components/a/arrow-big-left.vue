<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dkv48acbf.css';
import '../../css/e/er43uykgn.css';
import '../../css/k/kstg-1bbk.css';
import '../../css/k/kqzevqbmi.css';
import '../../css/k/klzcy0ogc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dkv48acbf"><path class="er43uykgn"/><path class="kstg-1bbk wm-shine"/><path class="kqzevqbmi"/><path class="klzcy0ogc wm-deco"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons-kawaii:arrow-big-left" /></template>
