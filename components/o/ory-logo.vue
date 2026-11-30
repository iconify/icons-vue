<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cl3m5ab7v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cl3m5ab7v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:ory-logo" /></template>
