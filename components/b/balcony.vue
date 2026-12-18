<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/lodyuib3i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="lodyuib3i"/><line x1="12" x2="12" y1="3" y2="13.5"/><line x1="3" x2="21" y1="13.5" y2="13.5"/><line x1="3" x2="21" y1="20.5" y2="20.5"/><line x1="4.5" x2="4.5" y1="13.5" y2="20.5"/><line x1="8.25" x2="8.25" y1="13.5" y2="20.5"/><line x1="12" x2="12" y1="13.5" y2="20.5"/><line x1="15.75" x2="15.75" y1="13.5" y2="20.5"/><line x1="19.5" x2="19.5" y1="13.5" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:balcony" /></template>
