<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pg6smrbzy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="pg6smrbzy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:clock-pencil" /></template>
