<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zrezdwbgi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zrezdwbgi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:chevron-left-solid" /></template>
