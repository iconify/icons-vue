<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f3uwrz6uf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f3uwrz6uf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:waterfall-fill" /></template>
