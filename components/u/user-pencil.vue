<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p8f52r7fz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="p8f52r7fz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-pencil" /></template>
