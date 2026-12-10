<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dyf3jbbba.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="dyf3jbbba"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:xylophone-bold" /></template>
