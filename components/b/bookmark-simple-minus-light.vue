<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zwygccbjr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="zwygccbjr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-minus-light" /></template>
