<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/d2thwablv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="d2thwablv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-up-fill" /></template>
