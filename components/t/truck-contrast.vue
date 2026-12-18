<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nur9po_9e.css';
import '../../css/s/sq_u8wbsb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nur9po_9e"/><path class="sq_u8wbsb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:truck-contrast" /></template>
