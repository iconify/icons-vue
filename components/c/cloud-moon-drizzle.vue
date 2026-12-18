<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/ic5f75rby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="ic5f75rby"/><line x1="12.5" x2="12" y1="18" y2="19.5"/><line x1="16.5" x2="16" y1="18" y2="19.5"/><line x1="20.5" x2="20" y1="18" y2="19.5"/><line x1="14.5" x2="14.08" y1="20.25" y2="21.5"/><line x1="18.5" x2="18.08" y1="20.25" y2="21.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:cloud-moon-drizzle" /></template>
