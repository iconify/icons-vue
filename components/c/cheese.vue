<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/ncm68-pah.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ncm68-pah"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:cheese" /></template>
