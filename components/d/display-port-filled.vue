<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncu7qz6xl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ncu7qz6xl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:display-port-filled" /></template>
