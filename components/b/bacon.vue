<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vws9znaby.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vws9znaby"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bacon" /></template>
