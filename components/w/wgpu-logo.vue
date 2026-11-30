<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/i/ii0d2nxmv.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="ii0d2nxmv"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:wgpu-logo" /></template>
