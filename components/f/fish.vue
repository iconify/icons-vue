<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/l/l1us8zjxe.css';
import '../../css/v/vi53v1bez.css';
import '../../css/k/kedv5vgtu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><path class="l1us8zjxe"/><circle class="vi53v1bez"/><path class="kedv5vgtu"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:fish" /></template>
