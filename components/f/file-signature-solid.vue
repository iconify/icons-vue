<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zxsstubhx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zxsstubhx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="withicons:file-signature-solid" /></template>
