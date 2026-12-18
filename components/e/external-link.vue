<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/c/cgb6m1byh.css';
import '../../css/b/b-0w7abnw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="cgb6m1byh"/><line x1="11" x2="20" y1="13" y2="4"/><path class="b-0w7abnw"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:external-link" /></template>
