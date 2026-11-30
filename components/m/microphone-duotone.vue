<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/b/bp40q4rof.css';
import '../../css/l/lr02_ebwb.css';
import '../../css/b/byaulp4rx.css';
import '../../css/r/rbhjlsbao.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><rect class="bp40q4rof"/><path class="lr02_ebwb"/><path class="byaulp4rx"/><path class="rbhjlsbao"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:microphone-duotone" /></template>
