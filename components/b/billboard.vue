<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/wpzg0gj1m.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="wpzg0gj1m"/><line x1="7" x2="7" y1="15" y2="20.5"/><line x1="17" x2="17" y1="15" y2="20.5"/><line x1="4" x2="20" y1="20.5" y2="20.5"/><line x1="6" x2="14" y1="7.5" y2="7.5"/><line x1="6" x2="11" y1="11" y2="11"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:billboard" /></template>
