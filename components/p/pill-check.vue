<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dpd3aubmt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dpd3aubmt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:pill-check" /></template>
