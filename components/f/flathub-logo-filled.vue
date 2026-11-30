<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/a/awifbebjt.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="awifbebjt"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:flathub-logo-filled" /></template>
