<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/x/xr_kgv64v.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="xr_kgv64v"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:langflow-logo-filled" /></template>
