<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/u2-ej509e.css';
import '../../css/d/dmzu3ubtm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="5" x2="19" y1="12" y2="12"/><circle class="u2-ej509e"/><circle class="dmzu3ubtm"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:divide" /></template>
