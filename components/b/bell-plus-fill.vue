<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v888-cbtx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="v888-cbtx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:bell-plus-fill" /></template>
