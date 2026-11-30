<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nk1w5cb8k.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nk1w5cb8k"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ovh-logo" /></template>
