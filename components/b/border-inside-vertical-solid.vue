<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ed2tqqbai.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ed2tqqbai"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:border-inside-vertical-solid" /></template>
