<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/b/b-0w7abnw.css';
import '../../css/x/x9c0cgb-e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="14" x2="20" y1="10" y2="4"/><path class="b-0w7abnw"/><line x1="10" x2="4" y1="14" y2="20"/><path class="x9c0cgb-e"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:arrows-expand" /></template>
