<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/izhln2b9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="izhln2b9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:automattic-logo-filled" /></template>
