<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vyc5xubel.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="vyc5xubel"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:flag-slash-light" /></template>
