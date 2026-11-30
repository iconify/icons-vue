<script setup>
import { Icon } from '@iconify/css-vue';
import '../../css/p/plt32v25y.css';

const props = defineProps(["width","height"]);

const viewBox = {"width":24,"height":24};
const content = `<path class="plt32v25y"/>`;
</script>
<template><Icon :width="width" :height="height" :viewBox="viewBox" :content="content" fallback="kineticons:planetscale-logo-filled" /></template>
