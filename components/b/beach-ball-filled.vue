<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cj2s3ubwk.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="cj2s3ubwk"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:beach-ball-filled" /></template>
