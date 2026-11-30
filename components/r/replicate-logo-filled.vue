<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/b/bgnfxzb9t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="bgnfxzb9t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:replicate-logo-filled" /></template>
