<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/c3s-ymbet.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="c3s-ymbet"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:statuspage-logo-filled" /></template>
