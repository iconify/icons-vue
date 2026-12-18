<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eysqs6bhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eysqs6bhg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:chevron-expand-horizontal" /></template>
