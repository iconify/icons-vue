<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/elnxv6qkp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="elnxv6qkp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elasticsearch-logo-filled" /></template>
