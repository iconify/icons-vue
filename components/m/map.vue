<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/ajfyxmbfd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ajfyxmbfd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:map" /></template>
