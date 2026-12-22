<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/utq26bc_r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="utq26bc_r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:circle-question-mark-filled" /></template>
