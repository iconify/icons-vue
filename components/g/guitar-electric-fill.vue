<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lib9c8mtf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="lib9c8mtf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:guitar-electric-fill" /></template>
