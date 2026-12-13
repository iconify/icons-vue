<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nxyzy6kgh.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="nxyzy6kgh"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:mountain-snow-filled" /></template>
