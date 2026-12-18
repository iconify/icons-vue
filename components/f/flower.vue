<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/m/m7r56db9z.css';
import '../../css/z/z-ze1jbyb.css';
import '../../css/a/a3f3knoix.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="m7r56db9z"/><circle class="z-ze1jbyb"/><line x1="12" x2="12" y1="13.75" y2="21"/><path class="a3f3knoix"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:flower" /></template>
