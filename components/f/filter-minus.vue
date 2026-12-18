<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/j_70tcb4w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="j_70tcb4w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:filter-minus" /></template>
