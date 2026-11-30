<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uwh-ylxib.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uwh-ylxib"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:gitlab-logo-filled" /></template>
