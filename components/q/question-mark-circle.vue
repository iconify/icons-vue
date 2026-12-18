<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dz88bu9_f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dz88bu9_f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:question-mark-circle" /></template>
