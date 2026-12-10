<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/err-6fgeb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="err-6fgeb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:map-pin-check-light" /></template>
