<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/o/o-pyw2b4j.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="o-pyw2b4j"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:rotate-3d" /></template>
