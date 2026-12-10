<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f6hvnrisc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="f6hvnrisc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:package-open-light" /></template>
