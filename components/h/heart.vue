<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/edgh1u02t.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="edgh1u02t"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:heart" /></template>
