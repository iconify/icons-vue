<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/z/zp7c07-9u.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="zp7c07-9u"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:contentstack-logo" /></template>
