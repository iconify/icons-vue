<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/uvea1gb7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="4" x2="20" y1="5.5" y2="5.5"/><line x1="11" x2="20" y1="10" y2="10"/><line x1="11" x2="20" y1="14" y2="14"/><line x1="4" x2="20" y1="18.5" y2="18.5"/><path class="uvea1gb7z"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:outdent" /></template>
