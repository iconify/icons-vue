<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/v/vh9szvamp.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="vh9szvamp"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:python-logo" /></template>
