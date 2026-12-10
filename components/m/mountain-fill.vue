<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/fz023cbaj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="fz023cbaj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:mountain-fill" /></template>
