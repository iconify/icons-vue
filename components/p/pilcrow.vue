<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/f/far3tts6b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="far3tts6b"/><line x1="12" x2="12" y1="4.5" y2="19.5"/><line x1="16" x2="16" y1="4.5" y2="19.5"/><line x1="12" x2="18" y1="4.5" y2="4.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pilcrow" /></template>
