<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/blb_4qbni.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="20.5" x2="19.5" y1="12" y2="12"/><line x1="15" x2="13.5" y1="12" y2="12"/><line x1="9" x2="4" y1="12" y2="12"/><path class="blb_4qbni"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrow-dashed-left" /></template>
