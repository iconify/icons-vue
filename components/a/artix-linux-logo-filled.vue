<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/u/uejge0m_n.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="uejge0m_n"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:artix-linux-logo-filled" /></template>
