<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cq5evobyi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cq5evobyi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pikaicons:gift" /></template>
