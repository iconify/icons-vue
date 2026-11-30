<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/q/qs13i154w.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="qs13i154w"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:processing-foundation-logo-filled" /></template>
