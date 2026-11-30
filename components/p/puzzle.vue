<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/s_cu7q-8b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="s_cu7q-8b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:puzzle" /></template>
