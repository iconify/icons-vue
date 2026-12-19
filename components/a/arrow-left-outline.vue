<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ag-6m8z8j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ag-6m8z8j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="fmicon:arrow-left-outline" /></template>
