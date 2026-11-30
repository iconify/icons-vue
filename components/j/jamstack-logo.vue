<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v2x8hjbio.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v2x8hjbio"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jamstack-logo" /></template>
