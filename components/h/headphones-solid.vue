<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/aby35nbob.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="aby35nbob"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:headphones-solid" /></template>
