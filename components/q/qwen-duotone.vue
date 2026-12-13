<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/obgrl1bnd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="obgrl1bnd primary"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:qwen-duotone" /></template>
