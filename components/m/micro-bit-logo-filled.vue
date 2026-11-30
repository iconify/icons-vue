<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zeba6abxx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zeba6abxx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:micro-bit-logo-filled" /></template>
