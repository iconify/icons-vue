<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qwzwyybky.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="qwzwyybky"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:hole-filled" /></template>
