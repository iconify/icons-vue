<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i6uym8hie.css';
import '../../css/i/i4u0h-lnz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i6uym8hie"/><line x1="6.75" x2="17.25" y1="13" y2="13"/><path class="i4u0h-lnz"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bathrobe" /></template>
