<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/emn915bup.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="emn915bup"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-magnifying-glass" /></template>
