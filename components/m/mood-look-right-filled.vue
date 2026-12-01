<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ulc__3o5b.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ulc__3o5b"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="tabler:mood-look-right-filled" /></template>
