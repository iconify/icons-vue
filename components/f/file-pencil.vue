<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zh4ftcc0o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="zh4ftcc0o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:file-pencil" /></template>
