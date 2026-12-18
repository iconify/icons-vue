<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/z/z38fyt7kj.css';
import '../../css/c/cfxjg5bht.css';
import '../../css/e/etoy27bpq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="z38fyt7kj"/><line x1="12" x2="12" y1="3.5" y2="10.25"/><circle class="cfxjg5bht"/><rect class="etoy27bpq"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pen-tool" /></template>
