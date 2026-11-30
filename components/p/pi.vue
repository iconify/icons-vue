<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/j/jyu57bibx.css';
import '../../css/d/d-hizkyos.css';
import '../../css/k/k9t1wbbrs.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="jyu57bibx"/><path class="d-hizkyos"/><path class="k9t1wbbrs"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:pi" /></template>
