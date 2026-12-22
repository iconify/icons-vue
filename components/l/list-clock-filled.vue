<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cud023o3i.css';
import '../../css/h/h76-i1bxp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="cud023o3i"/><path class="h76-i1bxp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="lucide-extended:list-clock-filled" /></template>
