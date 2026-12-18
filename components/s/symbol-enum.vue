<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/h/hb5cj9b1j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="hb5cj9b1j"/><line x1="10" x2="20.5" y1="5.5" y2="5.5"/><line x1="10" x2="18" y1="12" y2="12"/><line x1="10" x2="19" y1="18.5" y2="18.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:symbol-enum" /></template>
