<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/l/lyfh_vbdu.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="lyfh_vbdu"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:revenuecat-logo-filled" /></template>
