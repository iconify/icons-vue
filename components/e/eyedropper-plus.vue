<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/asca7bcfg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="asca7bcfg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:eyedropper-plus" /></template>
