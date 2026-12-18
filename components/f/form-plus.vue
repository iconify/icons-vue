<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/y/ym0d7sb3t.css';
import '../../css/j/jm5fu4s4a.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="3.5" x2="9" y1="3.5" y2="3.5"/><rect class="ym0d7sb3t"/><line x1="3.5" x2="9" y1="14" y2="14"/><path class="jm5fu4s4a"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:form-plus" /></template>
