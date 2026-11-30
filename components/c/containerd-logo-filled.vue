<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/p6hlg4_ad.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="p6hlg4_ad"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:containerd-logo-filled" /></template>
