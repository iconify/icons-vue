<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mt70r0aoq.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mt70r0aoq"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:football-filled" /></template>
