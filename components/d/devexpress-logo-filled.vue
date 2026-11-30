<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/pqy8sxb1r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="pqy8sxb1r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:devexpress-logo-filled" /></template>
