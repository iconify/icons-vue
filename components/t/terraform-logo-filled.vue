<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/h/hv_elnbrx.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="hv_elnbrx"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:terraform-logo-filled" /></template>
