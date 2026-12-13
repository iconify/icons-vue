<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xyf-2wb9f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xyf-2wb9f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:svelte-solid" /></template>
