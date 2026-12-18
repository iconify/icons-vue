<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/x/xe3penb0s.css';
import '../../css/y/y2mbagp7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="xe3penb0s"/><circle class="y2mbagp7v"/><line x1="8.85" x2="21" y1="16.55" y2="12.5"/><line x1="16" x2="16" y1="14.17" y2="20.5"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:wheelbarrow" /></template>
