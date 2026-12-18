<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/x_97n0bva.css';
import '../../css/e/e6cpdl9hj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="x_97n0bva"/><path class="e6cpdl9hj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:eraser-line-contrast" /></template>
