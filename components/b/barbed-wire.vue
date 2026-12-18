<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a2chtbc3q.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="20.5" y1="7.5" y2="7.5"/><line x1="3.5" x2="20.5" y1="16.5" y2="16.5"/><path class="a2chtbc3q"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:barbed-wire" /></template>
