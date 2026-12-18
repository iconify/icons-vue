<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/agb_ilbug.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="6.5" x2="6.5" y1="3" y2="21"/><line x1="17.5" x2="17.5" y1="3" y2="21"/><line x1="6.5" x2="17.5" y1="14" y2="14"/><path class="agb_ilbug"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:goalpost" /></template>
