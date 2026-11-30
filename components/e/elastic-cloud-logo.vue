<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/d/dgbsbr1kl.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="dgbsbr1kl"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elastic-cloud-logo" /></template>
