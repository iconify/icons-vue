<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncnl3srru.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ncnl3srru"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:plane-off-filled" /></template>
