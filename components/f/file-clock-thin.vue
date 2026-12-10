<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-ro8z7ce.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="v-ro8z7ce"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-clock-thin" /></template>
