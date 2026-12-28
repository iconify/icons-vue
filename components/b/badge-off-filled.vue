<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u8a0x7a5o.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u8a0x7a5o"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:badge-off-filled" /></template>
