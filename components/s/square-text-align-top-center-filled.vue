<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vaz6pua7e.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="vaz6pua7e"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:square-text-align-top-center-filled" /></template>
