<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i1c40-baw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i1c40-baw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="vadivam:paint-gun" /></template>
