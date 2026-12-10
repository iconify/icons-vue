<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uku-0kbpl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="uku-0kbpl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:router-fill" /></template>
