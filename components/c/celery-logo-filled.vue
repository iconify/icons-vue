<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/u8oxp2bqg.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="u8oxp2bqg"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:celery-logo-filled" /></template>
