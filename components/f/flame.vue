<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cb05hccqp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cb05hccqp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flame" /></template>
