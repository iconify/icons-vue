<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eu1t6abcw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="eu1t6abcw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-lock-light" /></template>
