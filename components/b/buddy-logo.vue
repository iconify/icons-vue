<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/eklyiojme.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="eklyiojme"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:buddy-logo" /></template>
