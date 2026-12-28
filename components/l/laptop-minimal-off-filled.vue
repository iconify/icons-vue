<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/heqhuubwo.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="heqhuubwo"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:laptop-minimal-off-filled" /></template>
