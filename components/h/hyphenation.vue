<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="20.5" x2="20.5" y1="3.5" y2="20.5"/><line x1="3.5" x2="11" y1="6.5" y2="6.5"/><line x1="14" x2="16.5" y1="6.5" y2="6.5"/><line x1="3.5" x2="16.5" y1="12" y2="12"/><line x1="3.5" x2="12" y1="17.5" y2="17.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:hyphenation" /></template>
