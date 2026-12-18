<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lqlx9abjh.css';
import '../../css/f/fto9egbym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="lqlx9abjh"/><path class="fto9egbym"/><line x1="8.5" x2="8.5" y1="10.25" y2="15.65"/><line x1="14.5" x2="18.5" y1="10" y2="10"/><line x1="14.5" x2="17" y1="13.5" y2="13.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:library-card" /></template>
