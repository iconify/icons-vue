<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/s/sibfztx0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="sibfztx0o"/><line x1="4" x2="8" y1="7.5" y2="7.5"/><line x1="4" x2="8" y1="12" y2="12"/><line x1="4" x2="8" y1="16.5" y2="16.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:notebook" /></template>
