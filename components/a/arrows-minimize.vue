<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/si4k9bcrr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="10" y1="4" y2="10"/><line x1="20" x2="14" y1="4" y2="10"/><line x1="20" x2="14" y1="20" y2="14"/><line x1="4" x2="10" y1="20" y2="14"/><path class="si4k9bcrr"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-minimize" /></template>
