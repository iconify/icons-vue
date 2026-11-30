<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/r/rgi2n-bzw.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="rgi2n-bzw"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:vultr-logo-filled" /></template>
