<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/i/i9ypncb9b.css';
import '../../css/q/qttokbh9s.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="i9ypncb9b"/><line x1="4" x2="8" y1="7.5" y2="7.5"/><line x1="4" x2="8" y1="12" y2="12"/><line x1="4" x2="8" y1="16.5" y2="16.5"/><path class="qttokbh9s"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:notebook-edit" /></template>
