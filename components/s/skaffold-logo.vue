<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/c/cgte9_jip.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="cgte9_jip"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:skaffold-logo" /></template>
