<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i1jpsis0y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="i1jpsis0y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:trash-arrow-up-light" /></template>
