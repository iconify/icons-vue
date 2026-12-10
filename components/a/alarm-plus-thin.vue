<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y07lhubrn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="y07lhubrn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:alarm-plus-thin" /></template>
