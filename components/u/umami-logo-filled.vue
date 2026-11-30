<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bnw9sybzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bnw9sybzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:umami-logo-filled" /></template>
