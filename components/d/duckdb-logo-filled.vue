<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ud3h0n58h.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ud3h0n58h"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:duckdb-logo-filled" /></template>
