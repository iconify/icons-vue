<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xl52o9bpj.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":256,"height":256};
const content = `<path class="xl52o9bpj"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="pullo:user-magnifying-glass-light" /></template>
