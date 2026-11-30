<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/ukbueqb5x.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ukbueqb5x"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:env-logo" /></template>
