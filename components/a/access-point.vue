<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/a/a-vmczbum.css';
import '../../css/k/k7ffaaber.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="a-vmczbum"/><line x1="10.5" x2="13.5" y1="7.5" y2="7.5"/><path class="k7ffaaber"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:access-point" /></template>
