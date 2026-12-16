<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qni5fjtdj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qni5fjtdj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-badge-solid" /></template>
