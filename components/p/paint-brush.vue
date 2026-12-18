<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nz6rj8ben.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nz6rj8ben"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:paint-brush" /></template>
