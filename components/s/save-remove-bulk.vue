<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cuyn6tgcc.css';
import '../../css/m/mnj6fqbmh.css';
import '../../css/c/cmf_8kuen.css';
import '../../css/q/q6yonubkm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="cuyn6tgcc"><path class="mnj6fqbmh"/><path class="cmf_8kuen"/><path class="q6yonubkm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:save-remove-bulk" /></template>
