<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hntgybcog.css';
import '../../css/w/w_9ecc_2n.css';
import '../../css/e/e7thvh4ea.css';
import '../../css/s/s7693bbml.css';
import '../../css/s/sopxz6vgg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<g class="hntgybcog"><line x1="2.75" x2="21.25" y1="4" y2="4"/><rect class="w_9ecc_2n"/><rect class="e7thvh4ea"/><rect class="s7693bbml"/><line x1="2.75" x2="21" y1="18" y2="18"/><path class="sopxz6vgg"/></g>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:message-queue" /></template>
