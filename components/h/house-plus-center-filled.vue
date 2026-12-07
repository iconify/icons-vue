<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uyn8g40xg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="uyn8g40xg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:house-plus-center-filled" /></template>
