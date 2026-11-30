<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/i6jdm-a9p.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="i6jdm-a9p"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hyper-logo" /></template>
