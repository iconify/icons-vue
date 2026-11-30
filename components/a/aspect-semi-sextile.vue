<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u5de3n5ym.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u5de3n5ym"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="esoteric:aspect-semi-sextile" /></template>
