<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ee_3ahb8d.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ee_3ahb8d"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:bluetooth-plus" /></template>
