<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nfi5e4b4f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nfi5e4b4f primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:conjunction-duotone" /></template>
