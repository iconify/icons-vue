<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eye3pcb2l.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eye3pcb2l"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:earmuffs" /></template>
