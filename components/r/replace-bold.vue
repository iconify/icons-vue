<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/az8magbhm.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="az8magbhm"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:replace-bold" /></template>
