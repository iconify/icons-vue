<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qgpm27b8h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="qgpm27b8h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-list-filled" /></template>
