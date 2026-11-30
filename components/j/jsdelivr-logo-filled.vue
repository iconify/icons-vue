<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/e/elz4_e-rf.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="elz4_e-rf"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:jsdelivr-logo-filled" /></template>
