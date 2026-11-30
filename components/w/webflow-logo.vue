<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/g/gtdwu5lnb.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="gtdwu5lnb"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:webflow-logo" /></template>
