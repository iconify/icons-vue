<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/y/y5l_mtbfi.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="y5l_mtbfi"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:scalar-logo-filled" /></template>
