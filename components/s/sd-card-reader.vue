<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/e/e7mxn6b3m.css';
import '../../css/d/de3831x-m.css';
import '../../css/l/l455612mj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="e7mxn6b3m"/><rect class="de3831x-m"/><circle class="l455612mj"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:sd-card-reader" /></template>
