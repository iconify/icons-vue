<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fo66atvvz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="fo66atvvz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:audio-description" /></template>
