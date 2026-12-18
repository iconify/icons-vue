<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/k/ke-3_7nbd.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="ke-3_7nbd"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:reddit-new-solid" /></template>
