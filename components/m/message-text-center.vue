<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jx0p4fbya.css';
import '../../css/r/rj2-2v3gg.css';
import '../../css/c/cy59dib3q.css';
import '../../css/r/rdkmgmm6o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="jx0p4fbya"><path class="rj2-2v3gg"/><path class="cy59dib3q"/><path class="rdkmgmm6o"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="biskit:message-text-center" /></template>
