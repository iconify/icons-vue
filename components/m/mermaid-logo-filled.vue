<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/f/f-f71pb6i.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="f-f71pb6i"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:mermaid-logo-filled" /></template>
