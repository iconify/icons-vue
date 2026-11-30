<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dt0cm9dhy.css';
import '../../css/r/r8-8iwbpb.css';
import '../../css/i/i00g8rb4h.css';
import '../../css/q/q-6axibvk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="dt0cm9dhy"><path class="r8-8iwbpb"/><path class="r8-8iwbpb"/><path class="i00g8rb4h"/><path class="q-6axibvk"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:key-square-duotone" /></template>
