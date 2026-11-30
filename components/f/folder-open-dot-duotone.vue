<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/rssz2qbpu.css';
import '../../css/b/bozcviofp.css';
import '../../css/u/u2ohqhuni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="rssz2qbpu"/><path class="bozcviofp"/><path class="u2ohqhuni"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:folder-open-dot-duotone" /></template>
