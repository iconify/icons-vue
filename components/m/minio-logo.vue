<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/n/n8fdc0_bc.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="n8fdc0_bc"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:minio-logo" /></template>
