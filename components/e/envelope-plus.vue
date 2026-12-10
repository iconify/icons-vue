<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rqajn7bua.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="rqajn7bua"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:envelope-plus" /></template>
