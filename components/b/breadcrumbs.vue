<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hsi8j4dhg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hsi8j4dhg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="nodo:breadcrumbs" /></template>
