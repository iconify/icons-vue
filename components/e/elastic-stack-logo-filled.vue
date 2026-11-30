<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/m/mr8fu-b2r.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="mr8fu-b2r"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:elastic-stack-logo-filled" /></template>
