<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/iciuc0bim.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="iciuc0bim"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:rustdesk-logo" /></template>
