<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zuscr4bsc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="zuscr4bsc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-top-left-filled" /></template>
