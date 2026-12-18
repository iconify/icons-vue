<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/v/vvc-0gm3n.css';
import '../../css/a/am7e-zb7u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3" x2="19" y1="4.5" y2="4.5"/><line x1="3" x2="19" y1="9.5" y2="9.5"/><line x1="3" x2="10.5" y1="14.5" y2="14.5"/><path class="vvc-0gm3n"/><path class="am7e-zb7u"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:playlist-clock" /></template>
