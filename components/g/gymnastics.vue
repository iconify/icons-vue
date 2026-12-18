<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/d/dqolircih.css';
import '../../css/b/b5pans9fd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><circle class="dqolircih"/><path class="b5pans9fd"/><line x1="5.5" x2="18.5" y1="20.75" y2="20.75"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:gymnastics" /></template>
