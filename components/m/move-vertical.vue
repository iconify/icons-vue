<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/ehez0f0tp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ehez0f0tp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kubai-line:move-vertical" /></template>
