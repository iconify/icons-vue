<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gqj0f6b6g.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="gqj0f6b6g"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bookmark-simple-x-fill" /></template>
