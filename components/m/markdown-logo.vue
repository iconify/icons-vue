<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/md4jpyb0f.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="md4jpyb0f"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:markdown-logo" /></template>
