<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e_1cizbor.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e_1cizbor"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:3-hexagons" /></template>
