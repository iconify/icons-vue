<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/q/q-n-2-b7w.css';
import '../../css/j/j2zo-kb8l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="12" x2="12" y1="3" y2="4.5"/><line x1="12" x2="12" y1="10" y2="14"/><line x1="12" x2="12" y1="19.5" y2="21"/><rect class="q-n-2-b7w"/><rect class="j2zo-kb8l"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:object-align-center" /></template>
