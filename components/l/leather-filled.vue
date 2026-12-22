<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/j/jit-99uwz.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="jit-99uwz"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:leather-filled" /></template>
