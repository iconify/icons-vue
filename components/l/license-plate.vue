<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/ebpr96rdy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ebpr96rdy"/><line x1="6.75" x2="6.75" y1="6.5" y2="17.5"/><line x1="9.75" x2="13" y1="12" y2="12"/><line x1="15" x2="18.25" y1="12" y2="12"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:license-plate" /></template>
