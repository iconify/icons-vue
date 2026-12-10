<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/a07u78fen.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="a07u78fen"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-pencil-light" /></template>
