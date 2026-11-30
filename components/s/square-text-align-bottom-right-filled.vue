<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dc-tqjb8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="dc-tqjb8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-bottom-right-filled" /></template>
