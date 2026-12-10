<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f9h3k1hvb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f9h3k1hvb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:globe-clock-bold" /></template>
