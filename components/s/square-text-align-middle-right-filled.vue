<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v-d91acmz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="v-d91acmz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-middle-right-filled" /></template>
