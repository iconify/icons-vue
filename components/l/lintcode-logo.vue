<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/nhg3twvld.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="nhg3twvld"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:lintcode-logo" /></template>
