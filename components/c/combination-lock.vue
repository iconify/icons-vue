<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/u/ungr4bcoz.css';
import '../../css/w/wlbh9acto.css';
import '../../css/d/d6-gr7bhn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><rect class="ungr4bcoz"/><path class="wlbh9acto"/><circle class="d6-gr7bhn"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:combination-lock" /></template>
