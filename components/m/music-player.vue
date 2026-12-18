<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/ft5dv1b6b.css';
import '../../css/n/n4lx3cc9h.css';
import '../../css/j/j0go-5zry.css';
import '../../css/s/s6dh-3j8m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="ft5dv1b6b"><path class="n4lx3cc9h"/><path class="j0go-5zry"/><path class="s6dh-3j8m"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:music-player" /></template>
