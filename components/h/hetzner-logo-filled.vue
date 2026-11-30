<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vnjhcn_ov.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vnjhcn_ov"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:hetzner-logo-filled" /></template>
