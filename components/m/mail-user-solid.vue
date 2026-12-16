<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/s/sqh466egy.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="sqh466egy"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="iconaut:mail-user-solid" /></template>
