<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mlh5dr08r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mlh5dr08r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:huggingface-solid" /></template>
