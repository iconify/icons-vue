<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/e70wu0bxr.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="e70wu0bxr"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="qingicon:tablet-smartphone" /></template>
