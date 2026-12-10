<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xe8z8ir8f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="xe8z8ir8f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-lock-bold" /></template>
