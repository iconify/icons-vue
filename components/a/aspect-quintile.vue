<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fl-n6ob_e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fl-n6ob_e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:aspect-quintile" /></template>
