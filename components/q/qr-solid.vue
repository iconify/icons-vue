<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/l6kbbtu7z.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path clip-rule="evenodd" class="l6kbbtu7z"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:qr-solid" /></template>
