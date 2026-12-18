<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z-zqytb9z.css';
import '../../css/j/jve3a9bba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="z-zqytb9z"/><path class="jve3a9bba"/><line x1="6.25" x2="6.25" y1="9.25" y2="11.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:network-card" /></template>
