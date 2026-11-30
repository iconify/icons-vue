<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/v3m4qlnwn.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="v3m4qlnwn"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:shopify-logo-filled" /></template>
