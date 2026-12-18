<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pr52f_b5y.css';
import '../../css/f/ftfleppyb.css';
import '../../css/l/lxgiclw3k.css';
import '../../css/n/n38di8k_m.css';
import '../../css/t/tnvshusni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="pr52f_b5y"><path class="ftfleppyb"/><path class="lxgiclw3k"/><path class="n38di8k_m"/><path class="tnvshusni"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:wifi" /></template>
