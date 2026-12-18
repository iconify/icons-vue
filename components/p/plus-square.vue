<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/es0hz10ey.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="es0hz10ey"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:plus-square" /></template>
